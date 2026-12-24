---
title: "[이야기머신] 0. 시작 - 컨셉과 부품"
date: 2026-07-10T15:40:00+09:00
draft: false
summary: "BMO처럼 말 걸면 대답하고, 말한 걸 동화 그림으로 뽑아주는 장치를 만들어보기로 함."
tags: ["raspberry-pi", "pi5", "thermal-printer", "bmo"]
series: ["Story Machine"]
series_order: 1
---

어드벤처 타임에 나오는 BMO 모양으로 장치를 하나 만들어보기로 함.

하고 싶은 건 두 가지.

- BMO처럼 말을 걸면 듣고 음성으로 대답해줌
- 내가 말한 내용으로 동화풍 그림을 AI로 만들어서 열전사 프린터로 뽑아줌

Stickerbox 같은 느낌.

brenpoly의 [be-more-agent](https://github.com/brenpoly/be-more-agent)를 참고했음.
로컬 LLM으로 돌아가는 BMO인데, 나는 이걸 API 기반으로 바꿔서 만들어보려고 함.

## 부품

| 부품 | 역할 |
|---|---|
| Raspberry Pi 5 2GB | 메인 컴퓨터 |
| 5" IPS 800×480 정전식 터치 | BMO 얼굴 |
| CASHINO CSN-A4L | 열전사 프린터 |
| MAX98357 I2S 앰프 + 3W 4Ω 스피커 | 음성 출력 |
| INMP441 마이크 | 음성 입력 |
| 버튼 2개 | 전원 / 동작 |
| USB-C PD 트리거 (100W 5A) + 5V 20A 스텝다운 | 전원부 |
| 3D 프린팅 하우징 | 외형 |

## 화면

먼저 Pi 5부터.

![](pi5.jpg)

처음엔 3.5인치짜리 작은 터치스크린으로 테스트해봤음.

![](screen-small.jpg)
![](screen-side.jpg)
![](screen-wiring.jpg)

![](screen-boot.jpg)

부팅 잘 됨.

![](screen-stack.jpg)

화면 뒤에 Pi를 붙이는 식으로 쌓아봄.

근데 3.5인치는 너무 작았음. 비율상 5인치가 적절해 보여서 5인치 HDMI로 바꿈.

## 프린터

CASHINO CSN-A4L 열전사 프린터.

![](printer-hello.jpg)

Hello World! 첫 출력 성공 ㅎㅎ

![](printer-label.jpg)

뒷면 라벨 보면 전원은 5~9V.
