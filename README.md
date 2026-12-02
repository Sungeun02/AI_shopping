<div align="center">

# AI_Shopping

**1인·소규모 가구가 동네 마트 공동 장보기 모임을 AI 추천으로 찾고, 채팅·영수증 정산·평점까지 한 곳에서 하는 웹 서비스**

2025.09 ~ 2025.12 · 강남대학교 · 2인 팀 프로젝트

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-AI_추천-EB5E28)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

<img src="docs/images/main.png" width="720" alt="AI_Shopping 메인 화면">

</div>

## 목차
- [소개](#소개)
- [주요 기능](#주요-기능)
- [화면](#화면)
- [구조](#구조)
- [AI 추천 매칭](#ai-추천-매칭)
- [기술 스택](#기술-스택)
- [시작하기](#시작하기)
- [폴더 구조](#폴더-구조)
- [만든 사람](#만든-사람)

## 소개
- **배경**: 1인·소규모 가구가 늘면서 오픈채팅으로 장보기 모임을 꾸리는 경우가 많아졌지만, 날짜·마트·사려는 품목이 맞는 모임을 찾기가 번거로움
- **해결**: 날짜·시간·마트 기준으로 장보기 방을 만들고, 내 위치·시간·관심 품목에 맞는 방을 AI가 추천. 모인 뒤에는 채팅, 영수증 OCR 정산, 서로 평점까지 이어짐
- **특징**: 만남 준비부터 장보기, 정산, 신뢰도 관리까지 한 서비스 안에서 처리

## 주요 기능
| 기능 | 설명 |
| --- | --- |
| 장보기 방 | 날짜·시간·마트·최대 인원·품목 카테고리로 방 생성. 마트는 서울시 대규모점포 공공데이터로 자동완성, 약속 10분 전 자동 마감 |
| AI 추천 매칭 | 내 위치(브라우저 위치 또는 카카오 주소 검색)에서 8km 안의 방을 거리·시간·카테고리·인원·방장 신뢰도 5가지로 XGBoost가 점수화해 매칭률 순으로 추천 |
| 채팅·알림 | 방마다 채팅방, 입장·퇴장·마감·정산 시스템 메시지, 참여·채팅 알림 |
| 영수증 정산 | 네이버 CLOVA OCR로 영수증의 품목·수량·단가·금액을 뽑고, 품목마다 나눌 사람을 체크하면 1인당 금액을 계산해 모두에게 공유 |
| 평점·신뢰도 | 정산이 끝난 방의 참여자끼리 한 번씩 0.5점 단위 평점, 받은 평점으로 신뢰도를 계산해 추천에 반영 |

## 화면
| 방 만들기 | AI 추천 받기 | AI 추천 결과 |
| :---: | :---: | :---: |
| <img src="docs/images/room-create.png" width="240"> | <img src="docs/images/ai-recommend-input.png" width="240"> | <img src="docs/images/ai-recommend-result.png" width="240"> |

| 채팅방 | 영수증 정산 | 평점 남기기 |
| :---: | :---: | :---: |
| <img src="docs/images/chat.png" width="240"> | <img src="docs/images/settlement.png" width="240"> | <img src="docs/images/rating.png" width="240"> |

## 구조
<img src="docs/images/architecture.png" width="720" alt="시스템 구조도">

```text
회원가입·로그인 → 방 만들기 / AI 추천으로 방 찾기 → 채팅 → 장보기 → 영수증 OCR 정산 → 서로 평점(신뢰도)
```

- **서버**: Django 하나에서 화면(템플릿)과 기능을 함께 처리
- **DB**: MySQL (Docker), 로컬에서 간단히 돌릴 때는 SQLite
- **외부 API**: 서울시 열린데이터(마트 목록), 카카오 로컬(주소 → 좌표), 네이버 CLOVA OCR(영수증)

## AI 추천 매칭
서비스 초기라 실제 사용 기록이 없어서, 선행 연구([MDPI, 2024](https://www.mdpi.com/2076-3417/14/23/10997))를 참고해 피처 가중치를 정하고 **가상 데이터 10,000개**를 만들어 학습했어요.

1. **후보 고르기**: 모집 중인 방 중 내 위치에서 8km 안 (geodesic 거리, 좌표계는 pyproj로 변환)
2. **피처 5개**: 거리, 희망 시간과의 차이, 카테고리 유사도(교집합 / 방 카테고리 수), 현재 인원, 방장 신뢰도
3. **점수**: StandardScaler로 정규화 → XGBoost가 참여(클릭) 확률을 예측 → 매칭률 순으로 정렬

모델 비교 (가상 데이터 기준)

| 모델 | 정확도 | 정밀도 | 재현율 | F1 | AUC |
| --- | --- | --- | --- | --- | --- |
| **XGBoost** | **0.840** | **0.865** | 0.930 | **0.897** | **0.888** |
| Random Forest | 0.822 | 0.833 | 0.952 | 0.889 | 0.881 |
| KNN | 0.818 | 0.854 | 0.913 | 0.882 | 0.820 |
| Logistic Regression | 0.808 | 0.830 | 0.933 | 0.879 | 0.861 |

최종 파라미터: `n_estimators=200`, `learning_rate=0.05`, `max_depth=3`, `early_stopping_rounds=20`. 학습된 모델은 `ml_models/`에 있어요.

## 기술 스택
| 분야 | 사용 |
| --- | --- |
| 서버 | Python 3.11, Django 4.2, APScheduler (방 자동 마감) |
| 화면 | Django 템플릿, HTML·CSS·JavaScript, Bootstrap 5 |
| DB | MySQL 8.4 (PyMySQL), SQLite (로컬 간단 실행) |
| AI·데이터 | XGBoost, scikit-learn, NumPy, geopy, pyproj |
| 외부 API | 서울시 열린데이터광장, 카카오 로컬 API, 네이버 CLOVA OCR |
| 인프라 | Docker, Docker Compose |

## 시작하기

### 필요한 것
- Docker Desktop (Docker로 실행할 때) 또는 Python 3.11
- API 키 (없어도 화면은 뜨지만 해당 기능만 동작하지 않음)
  - 서울 열린데이터광장 인증키 → 마트 자동완성
  - 카카오 REST API 키 → 주소로 위치 찾기
  - 네이버 CLOVA OCR (영수증) API 주소·Secret Key → 영수증 정산

### 설정
`.env.example`을 복사해 `.env`를 만들고 키 값 채우기 (`.env`는 올라가지 않음)
```bash
git clone https://github.com/Sungeun02/AI_shopping.git
cd AI_shopping
cp .env.example .env
```

### 실행 1: Docker (MySQL)
```bash
docker compose up --build -d
docker compose exec web python manage.py migrate
```
- 웹: http://localhost:8000
- DB 관리(Adminer): http://localhost:8082
- 처음 실행하면 MySQL이 준비되는 데 시간이 걸려요. `migrate`가 DB 연결 오류로 실패하면 잠시 뒤 다시 실행

### 실행 2: 로컬 (SQLite)
```bash
python -m venv venv
venv\Scripts\activate          # macOS·Linux: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
- 웹: http://127.0.0.1:8000
- 관리자 계정이 필요하면 `python manage.py createsuperuser`

## 폴더 구조
```text
AI_shopping/
├── ai_shopping/          # Django 프로젝트 설정 (settings, urls)
├── accounts/             # 앱 전체: 모델, 화면 처리, AI 추천, OCR 정산, 방 자동 마감 스케줄러
├── templates/            # HTML 화면 (메인, 채팅방, 프로필, 로그인 등)
├── static/               # CSS
├── ml_models/            # 학습된 XGBoost 모델과 스케일러
├── docs/                 # 작업 규칙, README 이미지
├── Dockerfile
├── docker-compose.yml    # web + MySQL + Adminer
└── requirements.txt
```

## 만든 사람
- 최소미
- 이성은

## 참고
- 작업 규칙: [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md)
- 추천 피처 근거: 위치 기반 POI 추천 연구, MDPI Applied Sciences 14(23), 2024 — https://www.mdpi.com/2076-3417/14/23/10997

## 라이선스
[MIT](LICENSE)
