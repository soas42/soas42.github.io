---
title: "[UWB 7] BU04 3개 + ESP32-S3: 웹 시각화, 캘리브레이션, 필터"
date: 2026-05-13T23:20:00+09:00
draft: false
summary: "UART 개수 제약으로 ESP32-S3로 교체하고, 웹 시각화와 캘리브레이션 지그를 만들었다. 재부팅과 간섭 문제를 해결하고 노이즈 필터를 시도했다."
tags: ["uwb", "esp32-s3", "webserver", "calibration", "kalman-filter"]
series: ["UWB Compass"]
series_order: 8
---

간단할 거라 생각했지만, 하다 보니 생각보다 문제가 많았다.

## 시스템 구조

{{< mermaid >}}
graph LR
  A0[BU04 Anchor 0] -- UART --> E[ESP32-S3 Mini]
  A1[BU04 Anchor 1] -- UART --> E
  A2[BU04 Anchor 2] -- UART --> E
  E -- Wi-Fi --> W[웹 브라우저 시각화]
{{< /mermaid >}}

BU04가 Tag의 위치 정보를 측정해 UART로 보내면, ESP32가 이를 받아 처리하고 Wi-Fi로 웹서버를 열어 시각화한다.

## 문제 1: 하드웨어 UART 개수

처음 쓰던 ESP32-S2 Mini는 하드웨어 UART를 **2개**까지만 지원한다. 즉 BU04를 2개밖에 연결할 수 없다. 몇 가지 대안을 검토했다.

| 대안 | 판단 |
|---|---|
| S2 두 개를 블루투스로 마스터-슬레이브 연결 | 블루투스 속도 한계, 슬레이브 쪽 지연 시 동작 불안정 우려 |
| BU04 2개로 240도만 구현 | 목표(360도)에 못 미침 |
| **ESP32-S3 Mini로 교체 (UART 3개)** | **채택.** 조금 더 비싸지만 구조가 가장 단순 |

![ESP32-S3 Mini](p007-000.jpg "ESP32-S3 Mini")
![기존에 쓰던 ESP32-S2 Mini](p007-002.jpg "기존에 쓰던 ESP32-S2 Mini")

## 펌웨어

BU04 0, 1, 2번에서 각각 JSON을 받아 좌표값만 변수에 저장하고, 웹 페이지가 `/data`로 요청하면 JSON으로 돌려주는 구조다. 웹 페이지는 50ms마다 데이터를 요청한다.

처음에는 파싱 주기와 웹 페이지의 요청 주기를 동기화해야 하는 줄 알았다. 그런데 값은 메모리에 올라가 있고 HTML이 그때그때 가져가는 구조라 따로 동기화할 필요가 없었다. 웹 GUI(HTML/JS)는 Claude의 도움을 받아 작성했다.

```cpp
#include <HardwareSerial.h>
#include <ArduinoJson.h>
#include <WiFi.h>
#include <WebServer.h>

HardwareSerial BU0(1);
HardwareSerial BU1(2);
HardwareSerial BU2(0);
static const int BU0_RX_PIN = 8;
static const int BU1_RX_PIN = 9;
static const int BU2_RX_PIN = 10;

const char* ssid = "";      // Wi-Fi 정보는 비워둠
const char* password = "";

WebServer server(80);
String buffer0 = "", buffer1 = "", buffer2 = "";
int currentX_0 = 0, currentY_0 = 0;
int currentX_1 = 0, currentY_1 = 0;
int currentX_2 = 0, currentY_2 = 0;

const char* html = R"rawliteral(
  <!-- 웹 GUI (HTML/CSS/JS) 생략 -->
)rawliteral";

// 각 Anchor의 JSON을 파싱하고 캘리브레이션 보정값을 더한다
void parse0(String json) {
  int startIdx = json.indexOf("{");
  if (startIdx >= 0) {
    JsonDocument doc;
    if (!deserializeJson(doc, json.substring(startIdx))) {
      currentX_0 = (int)doc["TWR"]["Xcm"] + 1;
      currentY_0 = (int)doc["TWR"]["Ycm"] - 9;
    }
  }
}
// parse1, parse2도 같은 구조 (보정값만 다름: +2/-15, +2/-14)

void handleRoot() { server.send(50, "text/html", html); }

void handleData() {
  String json = "{\"x0\":" + String(currentX_0) + ",\"y0\":" + String(currentY_0) +
                ",\"x1\":" + String(currentX_1) + ",\"y1\":" + String(currentY_1) +
                ",\"x2\":" + String(currentX_2) + ",\"y2\":" + String(currentY_2) + "}";
  server.send(50, "application/json", json);
}

void setup() {
  Serial.begin(115200);
  BU0.begin(115200, SERIAL_8N1, BU0_RX_PIN, -1);
  BU1.begin(115200, SERIAL_8N1, BU1_RX_PIN, -1);
  BU2.begin(115200, SERIAL_8N1, BU2_RX_PIN, -1);

  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) { delay(500); Serial.print("."); }
  Serial.println(WiFi.localIP());

  server.on("/", handleRoot);
  server.on("/data", handleData);
  server.begin();
}

void loop() {
  server.handleClient();
  while (BU0.available()) {
    char c = BU0.read();
    buffer0 += c;
    if (c == '\n' || c == '\r') { parse0(buffer0); buffer0 = ""; }
    if (buffer0.length() > 512) buffer0 = "";   // 버퍼 상한
  }
  // BU1, BU2도 같은 방식으로 처리
}
```

<!-- TODO: 전체 코드(웹 GUI 포함)를 GitHub 저장소에 올리고 링크 추가 -->

## 문제 2: 캘리브레이션

BU04에서 받은 값을 그대로 쓰면 기준 좌표계가 중심점에 맞춰져 있지 않아서, 실제 거리와 다른 엉뚱한 값이 나온다. 그래서 기준 좌표계에 맞춰 보정할 수 있도록 **캘리브레이션 지그**를 만들었다.

- 중앙의 Anchor 받침대를 조인트로 꽂을 수 있게 했다.
- 세 면 각각 8cm 거리에 Tag를 꽂을 수 있는 형태다.
- 각 Anchor와 마주 볼 때의 좌표를 (0, 9.2)로 설정했다. 받침대 중심에서 각 Anchor까지 거리가 약 1.2cm이기 때문이다.

위 코드의 `+1, -9` 같은 값이 이 지그로 구한 보정값이다.

![캘리브레이션 지그 모델링](p011-004.jpg "캘리브레이션 지그 모델링")
![출력한 지그](p012-006.jpg "출력한 지그")

![지그에 장착해 테스트](p013-008.jpg "지그에 장착해 테스트")

깔끔하진 않지만 우선 동작하는 게 먼저다. 잘 동작한다. 좌표가 튀어 보이는 건 Tag가 해당 Anchor의 커버리지를 벗어났기 때문이다.

## 문제 3: Wi-Fi 연결 중 재부팅

BU04 3개를 ESP32-S3에 묶고 전원까지 공급한 상태로 웹서버를 돌리자, Wi-Fi 연결 단계에서 재부팅이 반복됐다.

![Wi-Fi 연결 단계에서 반복되는 재부팅](p013-012.jpg "Wi-Fi 연결 단계에서 반복되는 재부팅")

| 가설 | 시도 | 결과 |
|---|---|---|
| 처리 속도 한계 | 새로고침 주기 늘리기 | 변화 없음 |
| USB UART와 부팅 시 충돌 | 외부 전원으로 공급 | 변화 없음 |
| **ESP32의 전원 공급 부족** | S3에는 UART만 연결하고, BU04 전원은 별도의 S2에서 공급 | **해결** |

최종적으로는 배터리와 벅부스트 컨버터로 전원을 공급할 예정이라, 지금은 임시방편으로 이렇게 쓰고 있다.

## 문제 4: 좌표 튐 (간섭)

ESP32가 가까이 있으면 좌표값이 달라지거나 튀는 현상이 생겼다. ESP32의 Wi-Fi 신호와 간섭이 생기는 것으로 추정했고, 점퍼선으로 15cm 정도 떨어뜨리자 사라졌다.

## 노이즈 필터

BU04는 산업용이 아닌 개발용 모듈이라 정밀도가 높지 않고, 출력하는 좌표가 raw 값이라 노이즈와 튐이 심하다. 그래서 먼저 이상치를 제거하고, 부드럽게 움직이도록 필터를 적용해야 한다. 대표적인 방법은 지수이동평균과 칼만 필터다.

**지수이동평균(EMA)**

```text
y = a · x_현재 + (1 − a) · y_이전      (a: 평활 계수)
```

현재 값과 이전 출력에 가중치를 줘서, 출력에 현재 값뿐 아니라 이전 출력도 반영되게 한다.

**칼만 필터**

```text
y = x_예측 + K · (x_측정 − x_예측)
K = P / (P + R)      (P: 예측 오차, R: 측정 오차)
```

가중치를 이용해 추정치를 낸다는 점은 EMA와 같지만, EMA가 이전 값과 현재 값에 가중치를 준다면 칼만 필터는 **측정치와 예측치**에 가중치를 준다. 예측 오차 P는 매 회차 갱신되고, 측정 오차 R은 센서 자체의 하드웨어 오차라 상수로 둔다.

칼만 필터를 적용해 봤는데 값이 이상하게 나온다. 측정 오차 설정에 문제가 있는 것 같아 더 조정해 봐야 한다.

## 다음 단계

- **커버리지 판단 알고리즘**: BU04는 각각 120도만 인식하고 범위를 벗어나면 노이즈만 출력한다. 현재 Tag가 어느 Anchor의 영역에 있는지 판단해서 해당 모듈의 데이터를 쓰도록 해야 한다. 관건은 두 영역이 겹치는 구간과 음영 구간을 어떻게 처리하느냐다.
- 칼만 필터 튜닝
- 배터리와 벅부스트 컨버터로 전원부 정리
- LED 디스플레이, 케이스와 통합

목표는 점점 커지는데 아직 완성된 결과물은 없다. 하나라도 빨리 완성해야겠다.

![](p015-016.jpg)
