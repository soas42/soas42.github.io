---
title: "[UWB] 7. 마인크래프트 나침반 - BU04 3개, 캘리브레이션, 필터"
date: 2026-05-13T23:20:00+09:00
draft: false
summary: "ESP32 S3로 BU04 3개 연결, 웹 시각화, 캘리브레이션 지그 제작, 재부팅 문제 해결, 필터 공부."
tags: ["uwb", "esp32-s3", "webserver", "calibration", "kalman-filter"]
series: ["UWB Compass"]
series_order: 8
---

미루고 미루고 미루다 이제서야 작성해보기 시작.

간단할 거라 생각했지만, 하다 보니 생각보다 문제점들이 많았음.

## 첫 번째 관문은 하드웨어 UART

내 프로젝트는 간략화하면 다음과 같은 구조임.

**BU04**(초광대역 통신장치, 거리 정보를 읽고 출력해줌) → **ESP32**(BU04가 쏴준 거리 정보를 읽어서 처리함, 일종의 중앙 처리장치) → **WiFi로 웹서버를 열어 시각화**

이때 BU04와 ESP32는 UART라는 통신 프로토콜을 통해 정보를 주고받음.

ESP32에는 버전이 굉장히 많은데, 내가 사용하고 있었던 건 ESP32 S2 Mini.
문제는 얘가 하드웨어 UART를 2개까지밖에 지원을 하지 않음, 즉 BU04를 2개밖에 연결할 수 없음.

그래서 ESP32 S2를 2개 사용해서 서로 블루투스 통신을 통해 Master-Slave 모드로 사용해볼까 고민해봄
→ 근데 블루투스 통신 속도 한계도 있고, Slave 쪽 BU04에 딜레이가 생기면 원활히 작동 안 할 거 같음

BU04가 각각 120도씩 지원하니까, 그냥 일단 2개 사용해서 240도만 구현해볼까 고민해봄
→ 가오 상함

서칭을 하다가, ESP32 S3 Mini는 UART 3개를 지원한다는 것을 알게 됨.
좀 더 비싸지만, 바로 질러버렸음.

![](p007-000.jpg)

요로코롬 생겨먹음.

![](p007-002.jpg)

이게 ESP32 S2.

BU04 3개 기반으로 코드를 다시 작성해줌.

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

const char* ssid = "";
const char* password = "";

WebServer server(80);

String buffer0 = "";
String buffer1 = "";
String buffer2 = "";

int currentX_0 = 0, currentY_0 = 0;
int currentX_1 = 0, currentY_1 = 0;
int currentX_2 = 0, currentY_2 = 0;

const char* html = R"rawliteral(
  <!-- 웹 GUI (HTML/CSS/JS) 코드는 길어서 생략 -->
)rawliteral";

void parse0(String json) {
  int startIdx = json.indexOf("{");
  if (startIdx >= 0) {
    JsonDocument doc;
    DeserializationError error = deserializeJson(doc, json.substring(startIdx));
    if (!error) {
      currentX_0 = (int)doc["TWR"]["Xcm"] + 1;
      currentY_0 = (int)doc["TWR"]["Ycm"] - 9;
    }
  }
}

void parse1(String json) {
  int startIdx = json.indexOf("{");
  if (startIdx >= 0) {
    JsonDocument doc;
    DeserializationError error = deserializeJson(doc, json.substring(startIdx));
    if (!error) {
      currentX_1 = (int)doc["TWR"]["Xcm"] + 2;
      currentY_1 = (int)doc["TWR"]["Ycm"] - 15;
    }
  }
}

void parse2(String json) {
  int startIdx = json.indexOf("{");
  if (startIdx >= 0) {
    JsonDocument doc;
    DeserializationError error = deserializeJson(doc, json.substring(startIdx));
    if (!error) {
      currentX_2 = (int)doc["TWR"]["Xcm"] + 2;
      currentY_2 = (int)doc["TWR"]["Ycm"] - 14;
    }
  }
}

void handleRoot() {
  server.send(50, "text/html", html);
}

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
  Serial.print("WiFi 연결 중");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.print("IP 주소: ");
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
    if (c == '\n' || c == '\r') {
      parse0(buffer0);
      buffer0 = "";
    }
    if (buffer0.length() > 512) buffer0 = "";
  }

  while (BU1.available()) {
    char c = BU1.read();
    buffer1 += c;
    if (c == '\n' || c == '\r') {
      parse1(buffer1);
      buffer1 = "";
    }
    if (buffer1.length() > 512) buffer1 = "";
  }

  while (BU2.available()) {
    char c = BU2.read();
    buffer2 += c;
    if (c == '\n' || c == '\r') {
      parse2(buffer2);
      buffer2 = "";
    }
    if (buffer2.length() > 512) buffer2 = "";
  }
}
```

GUI는 클로드의 도움으로 작성하였음.

BU04 0, 1, 2번 각각에서 json을 받아와서 각각 parsing해서 좌표값만 변수에 넣고
다시 웹에 json 형태로 건네주게 됨.

일단 새로고침 빈도는 50ms. parsing해서 뿌려주는 빈도랑 html 빈도가 같더라도,
동기화해주지 않으면 못 불러오는 구조인 줄 알았는데, 메모리에 올려두면 html이 불러들이는 구조라 걱정하지 않아도 됨.

잘된다 ㅎ.

## 두 번째 문제는 캘리브레이션

BU04를 처음 상태 그대로 데이터를 받아오면 기준 좌표계가 중심점에 맞춰져 있지 않기 때문에
물리적 기준 거리 대신 엉뚱한 값들을 뱉어냄.

그러므로 하드웨어 캘리브레이션 장치 같은 걸 제작해서 기준 좌표계를 기준으로 보정해주어야 함.

![](p011-004.jpg)

그래서 이렇게 제작해줌.

중앙 앵커 받침대에 조인트를 뚫어서 꽂을 수 있도록 하고
세 면 각각 8cm 간격에 tag를 꽂을 수 있는 형태.

Anchor 0, 1, 2와 마주 보고 있을 때의 좌표를 (0, 9.2)로 설정
(받침대의 정중앙점과 Anchor 0, 1, 2까지의 거리가 1.2cm 정도 되므로)

![](p012-006.jpg)

이렇게 생김. 난잡하지만 일단은 동작하는 게 우선이니.

잘 동작한다.

좌표가 튀는 것처럼 보이는 건 본인 커버리지를 벗어나서 그럼.

## 기타 이모저모

BU04 3개를 ESP32 S3에 묶고 전원 공급까지 하는 상태에서 웹서버를 돌려버리니까,

![](p013-008.jpg)
![](p013-012.jpg)

자꾸 이렇게 WiFi 연결에서 재부팅되는 현상이 반복됨.

처음엔 처리 속도 한계인 줄 알고 새로고침 빈도도 늘려보고,
USB UART랑 부팅 시 충돌하는 줄 알고 외부 전원으로 공급도 해봤는데 동일한 증상.

ESP32가 보내주는 전원 공급이 부족하다고 판단해서 ESP32 S3에는 UART만 물려주고,
전원 공급은 나머지 ESP32 S2로 해줬더니 현상이 해결됨.

이건 어차피 나중에 배터리 + 벅부스트로 전원 공급해주면 될 테니깐 일단은 임시방편으로 이렇게 사용함.

그리고 ESP32가 근처에 있으면 자꾸 좌표값이 달라지거나 튀는 현상이 발생함.

ESP32가 뿜는 WiFi 대역이랑 간섭이 나서 그러는 듯.

점퍼선으로 한 15cm 정도 띄워주었더니 사라짐.

## 필터

이게 산업용보단 개발용 모듈이고, 그리 정밀하지 않다 보니
뱉어내는 좌표값이 Raw 자체라 굉장히 노이즈나 간섭이 많이 발생해서 데이터가 튀는 현상이 보임.

따라서 부드럽게 이동하도록 필터 알고리즘을 짜주어야 함.

먼저 튀는 걸 잡기 위해서 이상치를 지우고, 필터를 사용해야 함.

필터엔 대표적으로 지수 이동 평균이나 칼만 필터 등이 있음.

지수 이동 평균은 생각보다 원리가 단순함.

```text
y = x_현재 * a + X_이전 * (1 - a)
(a는 평활계수)
```

정말 간단히 말하면, 현재와 이전 값에 가중치(a)를 사용해서
출력값에 현재뿐만 아니라 이전 출력치도 반영되게 함.

칼만 필터도 가중치를 사용하여 추정치를 출력한다는 공통점이 존재함.

다만 지수 이동 평균이 이전 값과 현재 값의 가중치를 사용했다면,
칼만 필터는 측정치와 예상치에 가중치를 활용함.

```text
y = x_예측값 + K(x_측정값 - 예측값)
```

이때 칼만 이득 K

```text
K = P / (P + R)
```

측정 오차와 예측 오차를 활용하여 칼만 이득을 도출함.

예측 오차는 매 회차마다 갱신되지만, 측정 오차는 센서 자체의 하드웨어 오차라서 상수 취급.

이게 칼만 필터를 사용한 건데, 측정 오차에 문제가 있는 건지
뭔가 값이 이상함. 좀 더 만져봐야 할 듯.

## 이제 해야 할 것

**판단 알고리즘**

앞서 말했듯, BU04는 개당 120도의 커버리지만 지원하고
그 범위를 넘어가 버리면 인식하지 못하고 노이즈만 출력해대므로,
본인의 지원 영역을 벗어나면 다음 BU04 데이터를 받아오도록 알고리즘을 짜야 됨.

문제는 두 영역 사이의 겹치는 구간이나, 음영 지역들을 어떻게 처리하냐에 달림.

이건 차근차근.

하다 보니까 점점 목표는 모닝에서 롤스로이스가 되어가는데
결과물은 딱히 없는 것 같네.

하나라도 빨리 완성을 해야...

![](p015-016.jpg)
