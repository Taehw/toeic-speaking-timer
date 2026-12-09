<div align="center">

<img src="og.png" alt="토익스피킹 타이머" width="720">

# 토익스피킹 타이머 · TOEIC Speaking Timer

**토익스피킹 Part 1~5와 실전 모의고사의 준비·답변 시간을 실제 시험 순서 그대로 재 주는 무료 연습 타이머**

[![바로 사용하기](https://img.shields.io/badge/%EB%B0%94%EB%A1%9C%20%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-taehw.github.io-1866c9?style=for-the-badge)](https://taehw.github.io/toeic-speaking-timer/)
&nbsp;
![설치 없음](https://img.shields.io/badge/%EC%84%A4%EC%B9%98-%EC%97%86%EC%9D%8C-2b2db5?style=for-the-badge)
![모바일 지원](https://img.shields.io/badge/%EB%AA%A8%EB%B0%94%EC%9D%BC-%EC%A7%80%EC%9B%90-0a8bd6?style=for-the-badge)

👉 **https://taehw.github.io/toeic-speaking-timer/**

</div>

---

## 왜 만들었나요?

토스(토익스피킹) 공부할 때 문제집을 펴 놓고 **매번 휴대폰 타이머로 45초, 30초, 15초를 맞추는 게 귀찮아서** 만들었어요.
파트를 고르고 **시작**만 누르면, 실제 시험처럼 안내 음성과 신호음에 맞춰 준비 → 답변 → 다음 문항까지 알아서 넘어가요.

> 문제는 나오지 않아요. 교재·기출·모의고사 책을 보면서 시간만 재는 용도예요.

## 화면

| 메인 | 연습 화면 | 모바일 |
|:---:|:---:|:---:|
| <img src="docs/menu.jpg" width="340" alt="메인 화면"> | <img src="docs/session.jpg" width="340" alt="연습 화면"> | <img src="docs/mobile.jpg" width="170" alt="모바일 화면"> |

## 주요 기능

- 🎯 **파트별 연습**: Part 1~5를 따로 골라 반복 연습
- 📝 **실전 모의고사**: 11문항을 처음부터 끝까지 실제 시험 순서로 (약 10분)
- 🔊 **실전 같은 안내 음성**: “Begin preparing now.” · “Begin speaking now.” + 삐 신호음
- ⏸️ **자유로운 조작**: 일시정지, 이전 단계, 다음 단계, 이 단계 다시하기, 처음부터
- 🪟 **Stop Speaking Now! 팝업**: 문항이 끝나면 팝업 후 다음 문항으로 자동 진행 (끄고 직접 넘길 수도 있어요)
- 📱 **반응형**: PC, 태블릿, 휴대폰 모두 지원. 화면 꺼짐 방지(Wake Lock)
- ⚡ **설치·가입 없음**: 웹페이지 하나, `index.html`만 내려받아 오프라인으로도 사용 가능

## 시간표 (2022년 6월 개편 현행 시험 기준)

| Part | 유형 | 문항 | 준비 시간 | 답변 시간 |
|---|---|---|---|---|
| Part 1 | 문장 읽기 (Read a text aloud) | Q1–2 | 45초 | 45초 |
| Part 2 | 사진 묘사 (Describe a picture) | Q3–4 | 45초 | 30초 |
| Part 3 | 질문에 답하기 (Respond to questions) | Q5–7 | 각 3초 | 15 / 15 / 30초 |
| Part 4 | 정보 보고 답하기 (Using information provided) | Q8–10 | 자료 45초 + 각 3초 | 15 / 15 / 30초 |
| Part 5 | 의견 제시 (Express an opinion) | Q11 | 45초 | 60초 |

## 진행 순서

```
Begin preparing now. 🔔 → 준비 시간 → 🔔
Begin speaking now.  🔔 → 답변 시간 → 🔔
Stop Speaking Now! (팝업) → 2초 후 다음 문항
```

- Part 3·4의 준비 3초는 실제 시험처럼 안내 음성 없이 지나가고 바로 “Begin speaking now.”가 나와요.
- Part 4는 자료 읽기 45초가 끝나면 바로 Q8로 이어져요.

## 단축키

| 키 | 동작 |
|---|---|
| `Space` | 시작 · 일시정지 · 계속 |
| `←` | 이전 단계 |
| `→` | 다음 단계 |
| `R` | 이 단계 다시 |
| `Esc` | 완료 팝업 닫기 |

## 로컬에서 쓰기

```bash
git clone https://github.com/Taehw/toeic-speaking-timer.git
```

`index.html`을 브라우저로 열면 끝이에요. 음성 파일은 HTML 안에 들어 있어서 인터넷 없이도 동작해요.

## English

A free, browser-based **TOEIC Speaking practice timer**. Pick a part (Part 1–5) or the full 11-question mock test, press start, and it runs the official preparation/response times in real test order with “Begin preparing now / Begin speaking now” cues and beeps. No questions are shown — use it alongside your own study book. Works on desktop and mobile, no install needed.

---

<div align="center">

도움이 됐다면 ⭐ **Star** 하나 눌러 주세요! 다른 수험생들도 찾기 쉬워져요.<br>
버그 제보나 기능 제안은 [Issues](https://github.com/Taehw/toeic-speaking-timer/issues)로 환영해요.

<sub>TOEIC® 및 TOEIC Speaking은 ETS의 등록 상표이며, 이 프로젝트는 ETS와 관련이 없는 개인 학습용 도구입니다.</sub>

</div>
