---
title: "[이야기머신] 1. 전원부"
date: 2026-08-04T15:05:00+09:00
draft: false
summary: "PD 트리거 + 스텝다운으로 전원부 구성. 스텝다운 입력 +, -를 반대로 꽂아서 하나 전사시킴."
tags: ["raspberry-pi", "pi5", "power", "pd-trigger", "3d-printing"]
series: ["Story Machine"]
series_order: 2
---

Pi 5랑 프린터, 앰프까지 전원 하나로 다 먹여야 돼서 전원부부터 잡았음.

```text
USB-C 충전기 → PD 트리거 → 5V 스텝다운 → Pi 5, 프린터, 앰프 (병렬)
```

![](modules.jpg)

PD 트리거(100W 5A)랑 6R8 스텝다운.

![](pd-trigger.jpg)

PD 트리거는 USB-C 충전기한테서 정해진 전압을 받아오는 모듈.
여기서 나온 전압을 스텝다운으로 5V로 내려서 쓰는 구조.

![](pd-buck.jpg)
![](pd-buck-2.jpg)

스텝다운 연결해서 테스트.

![](power-test.jpg)

{{< video src="power-test.mp4" >}}

Pi 5랑 화면까지 잘 켜짐.

![](stress-ng.jpg)

stress-ng로 부하도 걸어봄.

## 홀더

PD 트리거랑 USB 단자 넣을 홀더도 따로 뽑음.

![](pd-holder.jpg)
![](pd-holder-2.jpg)
![](pd-holder-3.jpg)

![](power-wiring.jpg)
![](charger.jpg)
![](temp.jpg)

부하 걸어놓고 온도 보니까 60.9°C.

Pi 5는 USB 전류 제한도 풀어줘야 함.

```text
# /boot/firmware/config.txt
usb_max_current_enable=1

# EEPROM
PSU_MAX_CURRENT=5000
```

## 그리고 전사

근데 6R8 스텝다운 입력 +, -를 반대로 연결해버림 ㅠ

그래서 새로운 걸로 주문함.

![](buck-green.jpg)
![](buck-green-2.jpg)

초록 단자대 달린 스텝다운.
5V / 4.2 / 3.3 / 3V 고정 전압 패드가 있음.

![](printer-power.jpg)

프린터 전원도 연결해서 테스트.

이 스텝다운이 나중에 사고를 치는데... 그건 4편에서.

## 참고

- 프린터 전원 근처엔 1000µF, 앰프 근처엔 100~470µF 정도 커패시터를 달아주는 게 좋다고 함.
- J2 전원 버튼은 Pi만 끔. 프린터랑 앰프는 계속 전원이 들어감.
