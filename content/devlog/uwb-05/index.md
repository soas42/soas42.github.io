---
title: "[UWB] 5. 마인크래프트 나침반 - INIT FAILED와 PDOA"
date: 2026-02-21T21:35:00+09:00
draft: false
summary: "2주 동안 INIT FAILED와 씨름함. 원인은 VDD1에 전원을 안 넣어서였음."
tags: ["uwb", "bu04", "pdoa", "troubleshooting"]
series: ["UWB Compass"]
series_order: 6
---

한동안 트러블슈팅으로 곤욕을 좀 치름.

일단 ESP32와 BU04 간의 통신엔 성공했지만, BU04에 기기 정보를 저장하는 과정에서 계속 오류를 뱉어내는 거임.
이거 해결한다고 2주 정도 쓴 듯.
스펙시트나 명령어셋도 굉장히 불친절하게 서술해 놓아서 참고할 만한 자료가 거의 없음. ㅠㅠ

일단 명령어셋을 따라서 설정해보았음.

> 첨부파일: BU03_BU04_AT_command_en_v1.0.6.pdf

기기 ID를 저장하는 명령어는 SETCFG를 통해 이루어짐.

```text
AT+SETCFG=기기ID,역할,채널,Device Rate(뭔지 잘 모르겠음)
```

기본적인 기기 ID는 65535로 설정되어 있음.

문제는 SETCFG로 기기 ID를 임의로 설정할 경우, 자꾸 INIT FAILED를 뱉어내면서 부팅을 실패함.
AT+SAVE를 같은 라인에 줘도 안 되고, UWBMODE를 바꿔봐도 안 되길래 납땜하다가 내부 핀이 떨어진 줄 알았음.

본사 블로그에 글도 써보고 중국어로 메일도 보내봤는데 답을 안 함 ㅋㅋ...

![](p030-034.jpg)

호주 테크 납품업체 블로그 글도 찾아보았는데, 이 방법으로 통신이 되어야 정상임.

- [bbs.ai-thinker.com](https://bbs.ai-thinker.com/) (본사 블로그)
- [Getting Started With Ultra-Wideband & Measuring Distances | Arduino & Pico Guide](https://core-electronics.com.au/guides/getting-started-with-ultra-wideband-and-measuring-distances-arduino-and-pico-guide/) (호주 납품업체 블로그)

> i've bought the BU04 on board model and i'm using it with esp32 s2 through uart(rx,tx). i succeeded at communicating with serial monitor, but after i tried to set SETCFG, i just throwing INIT FAILED.
> AT+SETCFG AT+SAVE -> as one line, it dosen't show INIT FAILED, but i does not save changed information.
>
> ```text
> AT+SETCFG
> -> setcfg ID:1, Role:1, CH:1, Rate:1
> 21:14:52.219 -> OK
> 21:14:52.219 -> INIT FAILED INIT FAILED....
> ```
>
> i can't type anything. if i don't change the ID(65535), it successfully saves information but it does not communicate each other. i dont know whats the problem

그래서 일단 ESP32를 브릿지로 통신하는 중인데, 본사 블로그를 보니까 자체적으로 USB가 달린 모델로 윈도우에 직접 꽂아서 사용하길래, USB to TTL 모뎀을 구매해서 직접 통신을 해보려고 하였음.

근데 예시 회로도를 자세히 들여다보니까,....

3.3V 외에도 VDD1에 전원을 인가해주어야 함...

이걸 몰라서 계속 삽질해 왔던 거. STM32에만 전원이 들어오고

![](p032-037.jpg)

DWM3000에는 전원이 들어오지 않아서 계속 부팅에 실패했던 거임.

추가로 납땜하고 전원을 병렬 처리해주었음.

ㅎ

![](p033-039.jpg)

정상적으로 저장되는 것을 볼 수 있음.

![](p033-041.jpg)

모뎀 간 거리 정보도 정상적으로 뱉어내는 것을 볼 수 있음.

문제는 이건 TWR, 단순 거리 측정 모드이고 내가 필요한 것은 PDOA를 활용한 각도 측정임.

그리고 PDOA 설정 명령어는 명령어셋에 정말정말 불친절하게 서술되어 있음. 이럴 거면 뭐 하러 썼나 싶을 정도로.

그래서 한참 뒤지다 보니까, 본사 공식 위키(Feishu Docs)를 발견하였음.

여기에 PDOA 모드 설정 방법이 서술되어 있음.

양쪽 기기 ID를 설정한 다음, UWBMODE를 PDOA로 바꾼 다음 저장해주면 된다고 함.

```text
AT+SETCFG -> AT+SETUWBMODE -> AT+SAVE
```

이렇게 양쪽 모드를 변경해주면, Tag 쪽에선 아직 바인딩이 안 되어서 에러가 계속 출력되고 (정상적이라고 위키에 쓰여 있음.)
Anchor 쪽에선 Tag를 찾았다고 표시됨.

그리고 위키에 나온 것 그대로 Anchor에게 ADDTAG를 주게 되면..

에러가 멈추고 정상적으로 둘이 바인딩됨.

![](p034-045.jpg)
![](p034-047.jpg)

근데 위키에는

```text
JS006C{"TWR":{"a16":"4096","R":115,"T":0,"D":76,"P":-123,"Xcm":-57,"Ycm":50,"O":408,"V":49152,"X":0,"Y":0,"Z":0}}
```

이런 형식으로 위치 정보를 뱉어낸다고 서술되어 있는데, 아무리 건드려도 이런 출력값을 뱉어내진 않음.

그러다가 아까 호주 납품업체 블로그 글이 생각났음.

기기에 UART 포트가 2개 있어, 지금 연결해놓은 UART1은 설정용, UART2는 정보 출력용이라고 함.

(스펙시트. PA2, 3이 UART2)

![](p035-049.jpg)

그래서 Anchor에 UART2도 추가로 납땜해서 시리얼 모니터를 봤더니..

![](p036-051.jpg)

ㅎ

정상적으로 값이 출력되는 것을 볼 수 있음.

이제 회로도 마저 짜고 코딩만 남은 듯 ㅎ

![](p037-053.jpg)
