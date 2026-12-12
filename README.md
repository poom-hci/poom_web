<div align="center">

<img src="docs/images/hero.png" width="100%" alt="품(POOM) — 음성 감정 인식 AI × 햅틱 쿠션" />

# 품 (POOM)

### 펫로스 증후군을 위한 음성 감정 인식 기반 햅틱 메모리얼 오브제

![Date](https://img.shields.io/badge/기간-2026.04_~_2026.06-6B7280?style=for-the-badge)
![Course](https://img.shields.io/badge/HCI개론-캡스톤디자인_2026-1E3A8A?style=for-the-badge)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)

**[🔗 화면 데모](https://poom-dashboard.vercel.app)** · **[📄 발표자료](docs/presentation.pdf)**

</div>

---

## 💭 왜 만들었나

국내 반려동물 양육 인구는 약 **1,500만 명**, 그리고 보호자의 약 **85%** 가 펫로스로 인한 상실감·우울감 같은 심리적 고통을 경험합니다. (한국펫사료협회, 2022)

반려동물을 잃은 슬픔은 주변에서 충분히 공감받기 어렵고, 기존의 기술적 지원은 대부분 텍스트 챗봇에 머물러 있습니다. **품**은 **음성에 담긴 감정을 AI로 분석해, 진동과 온열로 반응하는** 햅틱 쿠션입니다.

```
🎤 입력                  🧠 분석                          💗 위로 출력
오브제를 안고      →     음성 + 텍스트 멀티모달      →     심장박동 진동 + 온열 패드
감정을 말하기            5가지 감정 분류                   실시간 물리적 피드백
```

## 🧸 오브제

<div align="center">
<img src="docs/images/object.jpg" width="42%" alt="완성된 오브제" />
<img src="docs/images/object_inside.jpg" width="28%" alt="오브제 내부" />
<img src="docs/images/hardware.jpg" width="28%" alt="하드웨어 구성" />
</div>

- **형태:** 반려동물을 안던 행동을 이어받는 직사각형 소프트 쿠션. 발바닥 심볼 뒤에 진동 모터와 온열 패드를 배치하고, 반려견 이름을 새겨 개인화했습니다.
- **부품:** Arduino Uno · HC-06 블루투스 모듈 · 진동 모터 2개 · 온열 패드(N-Channel MOSFET 제어)
- **제어:** `millis()` 기반 상태 머신으로 `delay` 없이 심장박동(Lub-Dub) · 온열 · 블루투스 수신을 동시에 처리

## 📱 웹 앱

<div align="center">
<img src="docs/images/app_home.png" width="23%" alt="홈" />
<img src="docs/images/app_talk.png" width="23%" alt="음성으로 말 걸기" />
<img src="docs/images/app_diary.png" width="23%" alt="감정일기" />
<img src="docs/images/app_profile.png" width="23%" alt="펫 정보" />
</div>

| 화면 | 기능 |
| --- | --- |
| 🏠 **홈** | 강아지 방 배경(낮/밤, 품종 선택) · 오브제 상태(심박·온도) 표시 · **음성/텍스트로 말 걸기** · 온도 조절 · 햅틱 정지 |
| 📖 **감정일기** | 달력에서 날짜별 기록 확인 · 감정 배지와 확률 · 최근 7일 감정 흐름 |
| 🐾 **펫 정보** | 반려동물 정보 · 함께한 시간 · 회복 단계 · 추억 사진과 메모 |

<div align="center">
<img src="docs/images/app_result.png" width="23%" alt="감정 분석 결과" />
<img src="docs/images/app_diary_detail.png" width="23%" alt="감정 기록 상세" />
<img src="docs/images/app_register.png" width="23%" alt="반려동물 등록" />
</div>

## 🏗 시스템 구조

```
┌─────────────┐  음성(WebM) / 텍스트  ┌──────────────────────────┐   블루투스(HC-06)   ┌───────────┐
│  React 앱    │ ───────────────────▶ │ Flask 서버                 │ ─────────────────▶ │  Arduino  │
│  (poom-v2)  │ ◀─────────────────── │ faster-whisper (STT)      │    감정 신호 1글자   │ 진동·온열   │
└─────────────┘      감정 · 확률       │ → ONNX 감정 분류 (5클래스)    │                    └───────────┘
                                      │ → SQLite 감정일기           │
                                      └──────────────────────────┘
```

## 🤖 감정 인식 모델

**분류 체계** — 펫로스 맥락에 맞춰 Kübler-Ross 애도 5단계와 PBQ(Pet Bereavement Questionnaire)를 교차 매핑해 **슬픔 · 분노 · 불안 · 평온 · 행복** 5클래스를 정의했습니다.

**구조** — 음성(HuBERT-base, 768D)과 텍스트(KLUE-RoBERTa, 768D)를 이어 붙이는 **Late Fusion**

**데이터** — AI Hub 감정 분류용 대화 음성 데이터셋 43,991개 발화

| 모델 | Weighted Accuracy |
| --- | --- |
| CNN-LSTM + Attention (처음 시도) | 0.5300 |
| 음성 단독 (HuBERT) | 0.7967 |
| 텍스트 단독 (KLUE-RoBERTa) | 0.8307 |
| **Late Fusion (최종)** | **0.8694** |
| 참고: HuBERT + LLaMa2 (서강대 석사논문, 2024) | 0.8480 |

## 💗 감정별 햅틱 설계

아래는 최종보고서의 **설계값**입니다. 실제 펌웨어에 적용한 세부 값은 [`Arduino.txt`](poom-backend/Arduino.txt)에서 확인할 수 있습니다.

| 감정 | 심박 | 온도 | 의도 |
| --- | --- | --- | --- |
| 😢 슬픔 | 60 BPM | 38–40℃ | 느린 템포와 높은 온기로 안정 |
| 😠 분노 | 75 BPM | 36–38℃ | 격앙된 호흡을 차분한 템포로 유도 |
| 😰 불안 | 120 → 60 BPM | 37–39℃ | 점점 느려지는 박동으로 진정 |
| 😌 평온 | 68 BPM (간헐) | 36℃ | 잠든 생명체의 휴식 |
| 😊 행복 | 65 BPM | 37℃ | 잦아드는 진동으로 여운 |

## 🚀 실행 방법

### 백엔드

```bash
cd poom-backend
pip install flask flask-cors faster-whisper onnxruntime librosa tokenizers pyserial numpy
python server.py        # http://localhost:5000
```

- 감정 분류 모델 파일(`models/fusion_model.onnx`, `tokenizer.json`, `meta.json`)은 용량 문제로 저장소에 포함되어 있지 않습니다. 서버를 실행하려면 이 파일들을 `poom-backend/models/`에 넣어야 합니다.
- 아두이노에는 `Arduino.txt` 코드를 업로드하고, `server.py`의 블루투스 포트(`COM6`)를 본인 환경에 맞게 바꿔 주세요. 아두이노가 없어도 서버는 실행됩니다.

### 프론트엔드

```bash
cd poom-v2
npm install
npm start               # http://localhost:3000
```

서버 주소가 다르면 `REACT_APP_API_URL` 환경 변수로 지정합니다.

> [화면 데모](https://poom-dashboard.vercel.app)에서는 UI를 볼 수 있습니다. 감정 분석과 일기 저장은 로컬 서버가 필요합니다.

| API | 설명 |
| --- | --- |
| `POST /stt` | 음성 → 텍스트 → 감정 분석 → 오브제 신호 전송 |
| `POST /analyze_text` | 텍스트 감정 분석 |
| `POST /control` | 오브제 수동 제어 (온도 · 정지) |
| `GET` `POST /diary`, `GET /diary/dates` | 감정일기 조회 · 저장 |
| `GET /status` | 오브제 현재 상태 |

## 🔭 한계와 다음 단계

| 지금의 한계 | 다음에 할 것 |
| --- | --- |
| 텍스트만 입력하면 '평온'으로 치우치는 경향 | 텍스트 전용 경량 모델 추가 |
| 학습 데이터와 실제 펫로스 발화의 차이 | 펫로스 경험자 대상 사용성 평가 |
| 아두이노 연결 때문에 서버를 로컬에서만 실행 | 모델 경량화(INT8 양자화 등) 후 클라우드 배포 검토 |
| 음성 입력부터 햅틱까지 약 5~7초 지연(추정) | 실시간성 개선 |

## 👥 팀 ㅇㅈ

**송은지** · 이연제 · 송유정

---

<sub>2026년 HCI개론 캡스톤디자인 · 최종보고 2026.06</sub>
