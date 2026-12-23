---
title: "[UWB 6] JSON 파싱, 그리고 모듈 두 개를 태워먹다"
date: 2026-03-10T11:15:00+09:00
draft: false
summary: "엉망인 출력을 JSON 단위로 정리하고 값을 파싱했다. 그 과정에서 역결선으로 모듈 두 개를 잃고, 대신 360도 커버리지로 계획을 키웠다."
tags: ["uwb", "esp32", "arduinojson", "fusion360"]
series: ["UWB Compass"]
series_order: 7
---

## 출력 정리하기

BU04의 STM32가 내보내는 데이터는 줄바꿈이 엉망이라 읽기 힘들었다.

```text
19:38:06.618 -> JS006B{"TWR":
{"a16":"8834","R":5,"T":85072,"D":10,"P":134,"Xcm":-20,"Ycm":15,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
```

형식을 보면 `JSxxxx`라는 헤더로 시작해서 `}}`로 끝난다. 그렇다면 받은 문자를 버퍼에 담되 줄바꿈 문자는 무시하고, `}}`로 끝나는 지점에서 잘라 출력하면 된다고 생각했다.

```cpp
#include <HardwareSerial.h>

HardwareSerial BU(1);
static const int BU_RX_PIN = 17;
static const int BU_TX_PIN = 18;
String buffer = "";

void setup() {
  Serial.begin(115200);
  BU.begin(115200, SERIAL_8N1, BU_RX_PIN, BU_TX_PIN);
}

void loop() {
  while (BU.available()) {
    char c = BU.read();
    if (c == '\n' || c == '\r') continue;  // 줄바꿈 문자 무시
    buffer += c;
    if (buffer.endsWith("}}")) {           // 한 덩어리가 끝나면 출력
      Serial.println(buffer);
      buffer = "";
    }
  }
}
```

![정리된 JSON 출력](p017-017.jpg "정리된 JSON 출력")

한 줄에 하나씩 깔끔하게 출력된다.

## 값 추출: 첫 번째 시도

다음으로 X/Y 좌표와 거리(D)를 찾아 변수에 담도록 했다. 여기서부터 삽질이 시작됐다.

```cpp
void parse(String json) {
  int xIdx = json.indexOf("\"Xcm\":");
  int commaIdx = json.indexOf(",", xIdx);
  if (xIdx == -1) return;
  Serial.print("X:" + json.substring(xIdx + 6, commaIdx));

  int yIdx = json.indexOf("\"Ycm\":");
  commaIdx = json.indexOf(",", yIdx);
  if (yIdx == -1) return;
  Serial.print("Y:" + json.substring(yIdx + 6, commaIdx));

  int dIdx = json.indexOf("\"D\":");
  commaIdx = json.indexOf(",", dIdx);
  if (dIdx == -1) return;
  Serial.println("D:" + json.substring(dIdx + 4, commaIdx));
}
```

키마다 인덱스를 찾아 `substring`으로 잘라내고 덮어쓰는 방식이다. 지금 보면 메모리 사용이나 오버플로는 전혀 고려하지 않은 코드였다. 결과는 부팅 후 5초 정도만 정상 출력되다가 멈춰버렸다.

```text
19:38:06.618 -> X:-20Y:15D:10
19:38:06.650 -> X:-20Y:14D:5
19:38:06.683 -> X:-20Y:14D:9
```

## 두 번째 시도: ArduinoJson

`substring`을 남발하지 않고 ArduinoJson 라이브러리를 쓰기로 했다. 파싱을 함수로 분리해서 버퍼가 `}}`로 끝날 때만 호출하도록 했다.

```cpp
#include <ArduinoJson.h>

void parse(String json) {
  int startIdx = json.indexOf("{");
  if (startIdx >= 0) {
    JsonDocument doc;
    DeserializationError error = deserializeJson(doc, json.substring(startIdx));
    if (!error) {
      int X = doc["TWR"]["X"];
      int Y = doc["TWR"]["Y"];
      int D = doc["TWR"]["D"];
      Serial.println(X);  // 동작 확인용으로 X만 출력
    }
  }
}
```

그런데 이렇게 해도 출력되다가 멈췄다. ESP32의 처리 속도가 STM32의 출력 속도를 따라가지 못하는 건지, `endsWith` 판정에서 꼬이는 건지는 아직 확인하지 못했다.

> 이후 [7편](/devlog/uwb-07/)의 코드에서는 줄바꿈 문자를 기준으로 자르고, 버퍼 길이에 상한(512)을 두는 방식으로 바꿨다.

## 사고: 패드 손상과 역결선

더 큰 문제가 생겼다. 들고 다니다가 Anchor의 **PA9 패드가 떨어져 버렸다.** 설정용 UART라 당장은 괜찮지만 찜찜했다.

다행히 핀홀 쪽은 손상되지 않아서, 피복을 벗긴 선으로 PA9를 다시 연결했다(사진의 흰색 선). 그리고 역할을 바꾸기로 했다. BU04는 Anchor만 위치 데이터를 출력하고 Tag는 전원만 들어가 있으면 되기 때문에, 손상된 모듈은 Tag로 쓰고 멀쩡하던 Tag 모듈을 Anchor로 쓰기로 했다.

![PA9 패드 손상](p020-019.jpg "PA9 패드 손상")
![피복 벗긴 선으로 PA9 재연결](p021-020.jpg "피복 벗긴 선으로 PA9 재연결")

여기까지는 좋았다. 그런데 모듈을 바꿔 끼우는 과정에서 **VDD에 GND를 꽂는 실수**를 했다. 모듈이 혼자 뜨거워지는 게 느껴져서 급히 다시 연결했지만, 두 개 모두 고장 났다. 7만 원이 그렇게 사라졌다.

![역결선 직후](p022-021.jpg "역결선 직후")
![응답 없는 모듈](p023-022.jpg "응답 없는 모듈")

## 360도 커버리지로 확장

새 모듈을 기다리는 동안 찾아보니, BU04는 지원 각도가 **전면 120도로 제한**된다고 한다. 그래서 이왕 다시 사는 김에 **BU04 3개로 360도 커버리지**를 만들어 보기로 하고 4개를 주문했다. 끝낸 것도 없이 판이 자꾸 커지는 것 같긴 하다.

배송을 기다리는 동안 BU04 3개를 꽂을 슬롯을 모델링했다. Fusion의 Component 기능을 제대로 활용해 본 건 이번이 처음이다.

![작업 중인 책상](p024-023.jpg "작업 중인 책상")
![3개 슬롯 모델링](p025-026.jpg "3개 슬롯 모델링")
![위에서 본 삼각형 슬롯](p026-028.jpg "위에서 본 삼각형 슬롯")
![출력한 슬롯에 모듈 장착](p027-030.jpg "출력한 슬롯에 모듈 장착")
![3면에 BU04 장착](p028-031.jpg "3면에 BU04 장착")
![완성된 Anchor 조립체](p029-032.jpg "완성된 Anchor 조립체")

새 BU04가 오면 이어서 진행할 예정이다.

![](p029-033.jpg)
