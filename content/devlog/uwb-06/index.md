---
title: "[UWB] 6. 마인크래프트 나침반 - JSON 파싱과 7만 원 증발"
date: 2026-03-10T11:15:00+09:00
draft: false
summary: "JSON 파싱하다가 코드가 멈추고, VDD에 GND 꽂아서 BU04 두 개 전사. 대신 3개로 360도 만들기로 함."
tags: ["uwb", "esp32", "arduinojson", "fusion360"]
series: ["UWB Compass"]
series_order: 7
---

그동안 많은 걸 했었음.

일단 BU04의 STM32가 JSON 형태로 뱉어내는 자료를 깔끔하게 줄바꿈시켜서 뱉어내도록 코드를 짜는 것부터 시작했음.

기존 Serial Monitor에서 받아오는 정보를 보면 이렇게 줄바꿈도 엉망이고 보기 힘든 형태로 자료를 뱉어내었음.

```text
19:38:06.618 -> JS006B{"TWR":
{"a16":"8834","R":5,"T":85072,"D":10,"P":134,"Xcm":-20,"Ycm":15,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
```

뱉어내는 형태를 보면 이렇게 "JSXXXX"라는 헤더에서 시작하여, "}}"로 끝나게 됨.

그렇다면 받아온 문자열을 buffer에 담은 다음, 줄바꿈 문자열은 무시한 다음 "}}"로 끝나는 부분에서 잘라서 출력해주면 될 거라고 생각했음.

```cpp
#include <HardwareSerial.h>
#include <ArduinoJson.h>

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
    if (c == '\n' || c == '\r') {  // 줄바꿈 문자열 무시
      continue;
    }
    buffer += c;
    if (buffer.endsWith("}}")) {
      Serial.println(buffer);       // buffer에 담은 다음 잘라줌
      buffer = "";
    }
  }
}
```

![](p017-017.jpg)

Serial Monitor 결과를 보면

```text
19:38:06.618 -> JS006B{"TWR":{"a16":"8834","R":5,"T":85072,"D":10,"P":134,"Xcm":-20,"Ycm":15,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
19:38:06.650 -> JS006A{"TWR":{"a16":"8834","R":6,"T":85110,"D":5,"P":131,"Xcm":-20,"Ycm":14,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
19:38:06.683 -> JS006A{"TWR":{"a16":"8834","R":7,"T":85135,"D":9,"P":143,"Xcm":-20,"Ycm":14,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
19:38:06.716 -> JS006B{"TWR":{"a16":"8834","R":8,"T":85160,"D":15,"P":145,"Xcm":-20,"Ycm":13,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
19:38:06.749 -> JS006B{"TWR":{"a16":"8834","R":9,"T":85185,"D":15,"P":136,"Xcm":-18,"Ycm":12,"O":0,"V":49152,"X":0,"Y":0,"Z":0}}
```

이렇게 JSON 자료형을 깔끔한 형태로 뱉어주는 것을 확인할 수 있음.

이제 뱉어내는 자료에서 X/Y(좌표), D(거리) 부분을 찾아 변수 안에 담게 만들어주었음.

근데 여기서부터 삽질이 시작됨.

```cpp
#include <HardwareSerial.h>

HardwareSerial BU(1);
static const int BU_RX_PIN = 17;
static const int BU_TX_PIN = 18;
String buffer = "";
float angle = 0.0;
float distance = 0.0;
int x = 0;
int y = 0;

void parse(String json) {
  int xIdx = json.indexOf("\"Xcm\":");
  int commaIdx = json.indexOf(",", xIdx);
  if (xIdx == -1) return;
  Serial.print("X:" + json.substring(xIdx + 6, commaIdx));

  int yIdx = json.indexOf("\"Ycm\":");
  commaIdx = json.indexOf(",", yIdx);
  if (yIdx == -1) return;
  Serial.print("Y:" + json.substring(yIdx + 6, commaIdx));

  int DIdx = json.indexOf("\"D\":");
  commaIdx = json.indexOf(",", DIdx);
  if (DIdx == -1) return;
  Serial.println("D:" + json.substring(DIdx + 4, commaIdx));
}

void setup() {
  Serial.begin(115200);
  BU.begin(115200, SERIAL_8N1, BU_RX_PIN, BU_TX_PIN);
}

void loop() {
  while (BU.available()) {
    char c = BU.read();
    if (c == '\n' || c == '\r') {
      continue;
    }
    buffer += c;
    if (buffer.endsWith("}}")) {
      Serial.println(buffer);
      parse(buffer);
      buffer = "";
    }
  }
}
```

딱 봐도 난잡하지 않은가?

buffer에서 "X"의 index를 찾아서 substring하고 덮어쓰고, "Y"의 index를 찾아서 substring하고 덮어쓰고....
메모리 활용은 전혀 고려하지 않은 걸 알 수 있음.
오버플로우도 생각하지 않았음.
지금 보면 아무 생각 없이 싼 코드인 것 같음.

이랬더니 Serial Monitor에서

```text
19:38:06.618 -> X:-20Y:15D:10
19:38:06.650 -> X:-20Y:14D:5
19:38:06.683 -> X:-20Y:14D:9
19:38:06.716 -> X:-20Y:13D:15
19:38:06.749 -> X:-18Y:12D:15
```

부팅으로 5초 정도만 정상적으로 출력되다가 멈춰버림.

substring을 남발하지 않고, json 라이브러리를 활용하기로 하였음.

json parsing을 함수로 만들어서 buffer가 "}}"로 끝날 시에 함수를 호출하도록 하여 코드가 멈추는 것을 방지함.
또한 오버플로우 코드도 추가해줌.

```cpp
#include <HardwareSerial.h>
#include <ArduinoJson.h>

HardwareSerial BU(1);
static const int BU_RX_PIN = 17;
static const int BU_TX_PIN = 18;
String buffer = "";

void parse(String json) {
  int startIdx = json.indexOf("{");
  if (startIdx >= 0) {
    String jsonString = json.substring(startIdx);
    JsonDocument doc;
    DeserializationError error = deserializeJson(doc, jsonString);
    if (!error) {
      int X = doc["TWR"]["X"];
      int Y = doc["TWR"]["Y"];
      int D = doc["TWR"]["D"];
      Serial.println(X);  // 동작하는지만 확인하기 위해 일단 X만 출력
    }
  }
}

void setup() {
  Serial.begin(115200);
  BU.begin(115200, SERIAL_8N1, BU_RX_PIN, BU_TX_PIN);
}

void loop() {
  while (BU.available()) {
    char c = BU.read();
    if (c == '\n' || c == '\r') {
      continue;
    }
    buffer += c;
    if (buffer.endsWith("}}")) {
      parse(buffer);
      buffer = "";
    }
  }
}
```

근데 이렇게 짜도 출력되다가 멈춰버림 ㅠ

ESP32의 연산 속도가 STM32가 뱉어내는 속도를 못 따라가는 건지, endsWith에서 꼬이는 건지 모르겠음.

문제는 더한 삽질이 시작됨.

들고 다니다가 Anchor의 PA9의 패드가 떨어져버림!!

설정용 UART라 당장은 상관없지만, 매우 찝찝해짐.

다행히 오른쪽 핀홀 파인 부분은 손상이 되지 않아서, 피복을 벗겨서 연결해서 이 친구를 tag용으로 전원만 넣어주기로 함.
그리고 원래 tag 용도로 쓰던 멀쩡한 친구를 anchor로 써주기로 함.

![](p020-019.jpg)

BU04는 Anchor만 위치 데이터를 뱉어내고, Tag는 그냥 전원만 넣어놓고 있으면 되는 구조.

긁어내고 피복 벗겨서 PA9에 납땜해줌. (흰색 선)

여기까진 좋았음. 근데,

![](p021-020.jpg)

바꿔 끼는 과정에서 VDD에 GND를 꽂는 말도 안 되는 짓거리를 행함.

어쩐지 BU04가 혼자 뜨거워지는 게 느껴짐.

부랴부랴 두 개 다 다시 정상적으로 꽂고 연결해봤는데...

![](p022-021.jpg)

2개 다 전사하심 ㅎㅎ

7만 원 증발

![](p023-022.jpg)

ㅗ

개빡쳐서 새로 주문한 거 올 때까지 손 떼기로 함. 뭐 할 수 있는 게 없기도 하고.

근데 찾아보니까 BU04는 지원 각도가 전면 120도로 제한된다길래, 그냥 하는 김에 BU04 3개로 360도 커버리지를 만들어보자!

라고 생각하고 4개를 질러버림.

끝내놓은 것도 없이 자꾸 판이 커지는 것 같긴 한데, 욕심이 자꾸 생기다 보니..

배송 오는 동안 BU04 3개를 꽂을 슬롯을 제작해보았음.

![](p024-023.jpg)
![](p025-026.jpg)

퓨전에서 Component를 제대로 활용해본 게 처음인 듯.

여튼 이런 식으로 3개를 꽂을 수 있게 제작해봄.

![](p026-028.jpg)
![](p027-030.jpg)
![](p028-031.jpg)

이런 느낌으로다가.

꽤 잘 만든 듯 ㅎ

새로 산 BU04 오면 마저 해볼 예정.

![](p029-032.jpg)
![](p029-033.jpg)
