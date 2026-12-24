---
title: "Story Machine"
date: 2026-12-24T18:00:00+09:00
draft: false
summary: "BMO 모양으로 말 걸면 대답하고, 말한 내용을 동화 그림으로 뽑아주는 장치. Pi 5 + 열전사 프린터 + I2S 오디오."
tags: ["raspberry-pi", "pi5", "thermal-printer", "i2s", "3d-printing", "in-progress"]
---

> **상태: 진행 중** · 2026년 7월 ~

## 개요

어드벤처 타임 BMO 모양의 독립형 장치. Stickerbox 비슷한 느낌.

- BMO처럼 말을 걸면 듣고 음성으로 대답함
- 내가 말한 내용으로 동화풍 그림을 AI로 만들어서 열전사 프린터로 뽑아줌

brenpoly의 [be-more-agent](https://github.com/brenpoly/be-more-agent)(로컬 LLM BMO)를 참고해서, API 기반으로 바꿔서 만드는 중.

## 시스템 구성

{{< mermaid >}}
graph LR
  MIC[마이크 INMP441] -- I2S --> PI[Raspberry Pi 5]
  PI -- VAD 후 음성 --> STT[STT API]
  STT --> LLM[LLM API]
  LLM --> TTS[TTS API]
  TTS --> PI
  PI -- I2S --> AMP[앰프 MAX98357 + 스피커]
  LLM -- 그림 프롬프트 --> IMG[이미지 생성 API]
  IMG --> PI
  PI -- 디더링 후 USB --> PRN[열전사 프린터]
  PI -- HDMI --> LCD[5인치 화면 · BMO 얼굴]
{{< /mermaid >}}

## 하드웨어

| 부품 | 역할 |
|---|---|
| Raspberry Pi 5 2GB | 메인 컴퓨터 |
| 5" IPS 800×480 정전식 터치 | BMO 얼굴 |
| CASHINO CSN-A4L | 열전사 프린터 |
| MAX98357 I2S 앰프 + 3W 4Ω 스피커 | 음성 출력 |
| INMP441 마이크 | 음성 입력 |
| USB-C PD 트리거 (100W 5A) + 5V 20A 스텝다운 | 전원부 |
| 3D 프린팅 하우징 | 직접 모델링 (2차) |

## 주요 문제와 해결

| 문제 | 원인 / 판단 | 해결 |
|---|---|---|
| 첫 스텝다운 고장 | 입력 +, -를 반대로 연결 | 새 스텝다운(초록 단자대)으로 교체 |
| 스텝다운 아래쪽 필라멘트가 녹음 | 초록 스텝다운 발열 | 모델링 갈아엎으면서 6R8 방열판 스텝다운(5V 20A)으로 교체 |
| 벽 수축 | 앞, 뒤, 벽을 따로 출력 | 필라멘트 색상·회사 변경, 브림, 내부 채움 조정까지 해봤지만 동일하게 들뜸 |
| 부품을 하우징에 전부 직접 고정 | 1차 구조 | 2차에서 프린터 공간이랑 나머지 부품 공간을 분리하고, 중간 지지대와 소켓에 장착 |
| max98357a 오버레이를 켜면 마이크가 사라짐 | 오버레이 충돌 | googlevoicehat-soundcard 하나로 입출력 |
| 마이크 레벨이 낮음 | | 소프트웨어 증폭 |

<!-- TODO: 2차에서 벽 수축이 어떻게 됐는지 확인되면 위 표에 반영 -->

## 다음 단계

- [ ] STT, LLM, TTS, 이미지 생성 API 고르기
- [ ] 재생·녹음 동시 테스트, VAD 튜닝
- [ ] 동작 버튼 역할 확정
- [ ] 표정 PNG랑 효과음
- [ ] 인쇄 중 전원 안정성 확인

## 개발 일지

0. [시작 - 컨셉과 부품](/devlog/bmo-00/)
1. [전원부](/devlog/bmo-01/)
2. [첫 모델링과 벽 수축](/devlog/bmo-02/)
3. [1차 완성과 BMO 얼굴](/devlog/bmo-03/)
4. [갈아엎기 - 2차 모델링](/devlog/bmo-04/)
5. [소프트웨어 설계와 오디오](/devlog/bmo-05/)
