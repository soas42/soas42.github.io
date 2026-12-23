---
title: "[UWB 5] INIT FAILED와의 2주, 그리고 PDOA 모드"
date: 2026-02-21T21:35:00+09:00
draft: false
summary: "기기 ID를 바꾸면 부팅에 실패하던 문제의 원인은 VDD1 미연결이었다. 이후 PDOA 모드와 UART2 출력까지 확인했다."
tags: ["uwb", "bu04", "pdoa", "troubleshooting"]
series: ["UWB Compass"]
series_order: 6
---

ESP32와 BU04 사이의 통신에는 성공했지만, BU04에 기기 정보를 저장하는 과정에서 계속 오류가 났다. 이걸 해결하는 데 2주 정도 걸렸다. 스펙시트와 명령어셋 설명이 불친절해서 참고할 자료가 거의 없었다.

## 문제: SETCFG 후 INIT FAILED

기기 ID는 `SETCFG` 명령으로 설정한다.

```text
AT+SETCFG=<기기ID>,<역할>,<채널>,<Rate>
```

기본 기기 ID는 65535다. 문제는 ID를 다른 값으로 바꾸면 `OK` 다음에 `INIT FAILED`를 반복하면서 부팅에 실패하고, 이후로는 아무것도 입력할 수 없다는 점이었다.

![SETCFG 이후 INIT FAILED 반복](p030-034.jpg "SETCFG 이후 INIT FAILED 반복")

시도해 본 것들은 이렇다.

- `AT+SAVE`를 같은 줄에 붙여 보내면 `INIT FAILED`는 뜨지 않지만, 변경한 정보가 저장되지 않는다.
- `UWBMODE`를 바꿔봐도 같았다.
- ID를 기본값(65535)으로 두면 저장은 되지만, 모듈끼리 통신하지 않는다.

납땜하다가 내부 핀이 떨어진 줄 알았다. 제조사 [포럼](https://bbs.ai-thinker.com/)에 영어로 질문을 올리고 중국어로 메일도 보냈지만 답이 없었다. [Core Electronics의 UWB 가이드](https://core-electronics.com.au/guides/getting-started-with-ultra-wideband-and-measuring-distances-arduino-and-pico-guide/)도 찾아봤는데, 이 설정 방법대로라면 통신이 되는 게 정상이었다.

## 원인: VDD1 미연결

ESP32 브릿지 대신 USB-TTL 변환기로 PC와 직접 통신해 보려고 예시 회로도를 자세히 보다가 원인을 찾았다. **3.3V 외에 VDD1에도 전원을 인가해야 했다.**

![BU04 예시 회로도: VDD1](p032-037.jpg "BU04 예시 회로도: VDD1")

지금까지는 STM32에만 전원이 들어가고 DWM3000 칩에는 전원이 들어가지 않아서 부팅에 계속 실패했던 것이다. VDD1을 추가로 납땜하고 전원을 병렬로 연결했다.

![ID 설정 후 정상 저장](p033-039.jpg "ID 설정 후 정상 저장")

정상적으로 저장되고, 모듈 간 거리도 출력된다.

![거리 측정 결과](p033-041.jpg "거리 측정 결과")

## TWR에서 PDOA로

지금 동작한 건 TWR(Two-Way Ranging), 즉 단순 거리 측정 모드다. 나침반에 필요한 건 **PDOA(Phase Difference of Arrival)**, 위상차를 이용한 각도 측정이다.

PDOA 설정 명령어는 명령어셋 문서에 거의 설명이 없었는데, 제조사 공식 위키(Feishu 문서)에서 방법을 찾았다. 양쪽 모듈의 기기 ID를 설정하고, UWB 모드를 PDOA로 바꾼 다음 저장하면 된다.

```text
AT+SETCFG  →  AT+SETUWBMODE  →  AT+SAVE
```

양쪽 모드를 바꾸면 Tag 쪽에서는 아직 바인딩이 안 되어 에러가 계속 출력되고(위키에 따르면 정상), Anchor 쪽에서는 Tag를 찾았다고 표시된다. 여기서 Anchor에 `AT+ADDTAG`를 보내면 에러가 멈추고 둘이 바인딩된다.

![Anchor에 ADDTAG](p034-045.jpg "Anchor에 ADDTAG")
![바인딩 완료](p034-047.jpg "바인딩 완료")

## 위치 데이터가 안 나오는 문제

위키에는 JSON 형식으로 위치 정보를 출력한다고 되어 있었지만, 아무리 설정을 바꿔도 그런 출력이 나오지 않았다.

그러다 앞의 Core Electronics 글이 떠올랐다. BU04에는 **UART가 2개** 있고, 지금 연결해 둔 UART1은 설정용, **UART2(PA2/PA3)는 데이터 출력용**이었다.

![PA2/PA3 = USART2](p035-049.jpg "PA2/PA3 = USART2")
 Anchor의 UART2를 추가로 납땜하고 시리얼 모니터를 확인하니 정상적으로 값이 나왔다.

![UART2에서 출력되는 위치 데이터](p036-051.jpg "UART2에서 출력되는 위치 데이터")

이제 회로도를 마무리하고 코딩만 하면 된다.

![](p037-053.jpg)
