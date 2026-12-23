---
title: "[UWB] 4. 마인크래프트 나침반 - BU04 첫 통신"
date: 2026-02-08T22:13:00+09:00
draft: false
summary: "BU04 납땜하고 ESP32로 통신 테스트. ERR만 뱉어내다가 \\r\\n 문제였음."
tags: ["uwb", "bu04", "esp32", "uart", "troubleshooting"]
series: ["UWB Compass"]
series_order: 5
---

BU04 모뎀 산 게 와서 테스트해보기로 함.

영롱하게 생김!...

일단 데이터시트부터 뜯어봄.

![](p038-054.jpg)
![](p039-055.jpg)

Application Guide에 간단한 핀 맵핑을 올려놓았음.

3.3V 입력에, PA10/PA9로 UART 통신을 하게 되어 있음.
PA14/PA13은 STM32 펌웨어용 포트이고, NRST를 먹여서 리셋시킴.

일단 필수적인 핀들만 납땜해봄. 이거 하는 데만 거의 이틀 정도 걸린 듯.
납땜 패드가 너무 작아서 계속 떨어짐 ㅠ

![](p040-057.jpg)

PA9 쪽 패드가 엄청 더러워졌음... 망가졌을까 봐 걱정 엄청 함.

ESP32 S2 Mini에 물려서 테스트해봄.

시리얼 모니터로 기본적인 정보나 명령어만 먹도록 짜주기로 하였는데,... 여기서도 삽질을 꽤 함.

일단 BU03/04용 명령어 가이드부터 찾아 확인함.

![](p041-059.jpg)

AT? 를 입력받으면 정보를 뱉어내는 구조인 듯.

챗GPT한테 학습시킨 코드로 했더니 아무것도 안 뜨거나 자꾸 시리얼 모니터 입력이 안 먹힘;;

![](p042-060.jpg)

이때 납땜 너무 뗐다 붙였다 해서 떨어졌나 의심함.

좀 뒤지다 보니까 자사 블로그에서 올려놓은 가이드를 발견함.

[BU04 Tutorial 1: UWB indoor positioning and ranging test instructions](https://medium.com/@taraqiuaithinker/uwb-module-bu04-tutorial-1-uwb-indoor-positioning-and-ranging-test-instructions-ultra-low-power-318643110d63)

이 가이드는 나처럼 BU04 -> ESP32 -> PC로 브릿지를 안 거치고, BU04 -> PC로 직결한 거 같음.
SSCOM? 이라는 프로그램을 활용하는 듯 (아마 STM32용 통신 프로그램이겠지?)

뭔가 내가 잘못 연결한 건 없어 보이는데... Tx, Rx도 바꿔 껴보고 여러 번 뺐다 꼈다, NRST 뺀 채로도 해보고 이러다가

!!! 인코딩은 깨지지만 무언가 뱉어냄.

다만 입력은 안 먹음. 메세지가 뭔가 나오다가 짤린 느낌이 거하게 나서, `Serial.write`, `read`한 후에 delay를 주기로 함.
ESP32 S2 Mini인데 이게 무슨 USB CDC 방식이라 버퍼가 있다나?

!!! 첫 부팅 메세지는 다 뜨고 입력은 되는데, ERR만 뱉어냄.

![](p043-062.jpg)
![](p043-064.jpg)

한참 뒤져보니까, 줄 바꿔주는 `\r\n`을 줘야지만 STM32 쪽에서 인식을 하는 듯.

Both NL & CR로 바꾸고 다시 꽂아줌.

![](p044-066.jpg)
![](p044-068.jpg)

매우 잘 뱉어냄 ㅎㅎ

이제 하나 더 납땜해서 거리 재는 거 테스트해 볼 차례임.

이건 다음에...

![](p045-070.jpg)
![](p045-072.jpg)
![](p046-073.jpg)
