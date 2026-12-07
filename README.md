<div align="center">

<p><img src="./assets/header.svg?v=3" alt="JUSUNG HONG — 모델을 만들고, 서비스로 연결합니다." width="100%" /></p>

<p>
<a href="https://github.com/juuu-sung/juuu-sung/blob/main/docs/portfolio.pdf">
  <img src="./assets/portfolio-card.svg?v=3" alt="포트폴리오 보기 — 다섯 프로젝트의 기여, 설계 선택과 검증 결과 · PDF 22페이지" width="100%" />
</a>
</p>

<br />

### 안녕하세요, 홍주성입니다 👋

**AI를 일상에서 사용할 수 있는 서비스로 연결합니다.**

옷을 오래 입는 방법부터 안전한 귀갓길, 더 나은 환경까지.<br />
생활 속 문제를 발견하고, 데이터와 앱으로 해결하는 과정을 기록합니다.

</div>

<br />

## 🌱 About me

- **AI · 데이터** — 이미지 인식과 예측 모델을 서비스에 연결하는 데 관심이 있습니다.
- **앱 · 백엔드** — 모바일 화면부터 API와 데이터까지 이어지는 흐름을 만듭니다.
- **함께 만드는 경험** — 전공종합설계 PBL **Re:wear 팀장**으로 프로토타입 구현 후 고도화 중입니다.

<br />

## 🛠 Tech stack

<sub>논문 연구와 프로젝트에서 사용한 기술입니다.</sub>

**AI & Data**<br />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch" />
<img src="https://img.shields.io/badge/torchvision-7C83B8?style=flat-square" alt="torchvision" />
<img src="https://img.shields.io/badge/timm-879BB8?style=flat-square" alt="timm" />
<img src="https://img.shields.io/badge/XGBoost-496A81?style=flat-square" alt="XGBoost" />
<img src="https://img.shields.io/badge/LightGBM-507D5D?style=flat-square" alt="LightGBM" />

**Vision Models · 연구에서 활용**<br />
<img src="https://img.shields.io/badge/EfficientNet--B0-7C83B8?style=flat-square" alt="EfficientNet-B0" />
<img src="https://img.shields.io/badge/ResNet50-8C9EC4?style=flat-square" alt="ResNet50" />
<img src="https://img.shields.io/badge/MobileNetV2-8BAEA4?style=flat-square" alt="MobileNetV2" />
<img src="https://img.shields.io/badge/ViT--Small-B396B5?style=flat-square" alt="ViT-Small" />

**Mobile**<br />
<img src="https://img.shields.io/badge/React_Native-273849?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React Native" />
<img src="https://img.shields.io/badge/Expo-000020?style=flat-square&amp;logo=expo&amp;logoColor=white" alt="Expo" />
<img src="https://img.shields.io/badge/JavaScript-B49B22?style=flat-square&amp;logo=javascript&amp;logoColor=white" alt="JavaScript" />
<img src="https://img.shields.io/badge/Java-5382A1?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Android-3D8060?style=flat-square&amp;logo=android&amp;logoColor=white" alt="Android" />

**Backend & Database**<br />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white" alt="FastAPI" />
<img src="https://img.shields.io/badge/Node.js-417E38?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/Firebase-DD861B?style=flat-square&amp;logo=firebase&amp;logoColor=white" alt="Firebase" />
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&amp;logo=sqlite&amp;logoColor=white" alt="SQLite" />

<br />

## 🔬 Research

### 후반 분기형 멀티태스크 학습을 이용한 경량 의류 소재 다중 라벨 분류

> 📄 **한국정보기술학회 논문지 게재 · 제1저자**  
> **홍주성**, 박지홍, 김건우 · *Journal of KIIT*, Vol. 24, No. 11, pp. 17–36 · 2026.11.30  
> [논문 보기 ↗](https://doi.org/10.14801/jkiit.2026.24.11.17)

의류 이미지에서 **여러 소재의 포함 여부와 카테고리를 함께 예측**하고, **백본 공유 범위에 따른 소재 분류 성능과 모델의 정확도·효율 간 절충**을 연구했습니다.

- **데이터 구성** · AI-Hub 바닥 펼침 의류 이미지 **194,270장**의 의류 영역과 섬유 조성 정보를 활용해 **8개 소재 다중 라벨·12개 카테고리 분류** 과제 구성
- **구조 비교·검증** · EfficientNet-B0와 ViT-Small에서 **전체 공유 대비 후반 분기의 소재 Macro-F1 향상**을 반복 학습과 통계 검정으로 확인하고 카테고리 정확도 **약 91%** 유지
- **성능·효율 분석** · ViT-Small 후반 분기는 소재 **Macro-F1 0.6934** 기록. EfficientNet-B0 후반 분기·ECA는 **0.5885**로 성능이 낮지만, 해당 ViT 모델 대비 **파라미터 69.5% 감소·동일 CPU 추론 지연시간 약 80% 단축**
- **추가 실험·오류 분석** · 부가 채널 어텐션과 카테고리 감독의 효과를 비교하고, 희소 소재의 낮은 재현율과 혼방 의류의 소재 조합 예측 한계 분석

`Computer Vision` `Multi-label Classification` `Multi-task Learning` `Model Efficiency`

<br />

## 🚀 Projects

### 🔎 [DefectOps — 제조 이미지 이상탐지·검사 검토 시스템](https://github.com/juuu-sung/defectops)
**AI가 찾은 이상 징후를, 사람이 확인하고 근거를 남기는 검사 흐름으로.**

정상 제품 이미지로 이상을 찾는 모델의 실험부터 검사 API, 작업자 검토와 승인 이력까지 구현한 ML 엔지니어링 프로젝트입니다. 공개 데이터 기반 연구·로컬 프로토타입입니다.

- **모델 비교·검증** · 동일 Transistor 시험 자료에서 PaDiM 구성 **60.0%**, PatchCore 구성 **92.5%** 불량 검출률 비교(3-seed 평균·탐색 평가), 오경보와 실패 사례 분석
- **GPU 실행 최적화** · 약 **314만 개 정상 특징**을 **8GB GPU 환경**에서 분할 처리하고, 장시간 작업의 중간 저장·재개 구현
- **검사·검토 연결** · API 결과 자동 등록, 검토 수정 이력, 작업 절차서(SOP) 근거·승인·모의 티켓 추적

`Python` `PyTorch` `FastAPI` `Streamlit` `SQLite` `GitHub Actions`

[실험 결과와 적용 범위](https://github.com/juuu-sung/defectops#대표-결과) · [23초 합성 시연](https://github.com/juuu-sung/defectops#23초-합성-시연)

### 🌿 [Re:wear](https://github.com/juuu-sung/Re-wear-project)
**내 옷을 이해하고, 오래 입고, 다시 순환시키다.**

AI 의류 분석과 착용·세탁 기록, 리폼과 나눔을 연결하는 지속가능 옷 관리 플랫폼으로, 프로토타입 구현 후 고도화 중입니다.

- **AI 분석** · 의류 소재·카테고리 분류, 케어라벨 인식과 관리 가이드
- **모바일 서비스** · 디지털 옷장, 착용·세탁 캘린더, 커뮤니티
- **전공종합설계 PBL** · 팀장

`React Native` `Expo` `FastAPI` `PostgreSQL` `PyTorch` `YOLOv8`

### 🧡 [CareMate](https://github.com/juuu-sung/CareMate)
**시니어의 일상에, 든든한 돌봄을 더하다.**

시니어와 보호자를 연결하는 AI 생활·안전 돌봄 앱으로, 프로토타입 구현 후 고도화 중입니다.

- **음성 AI** · 고령자·방언 발화에 맞춘 Whisper 학습과 음성 대화
- **일상 관리** · 복약 알림·기록, 일정 관리와 음성 기반 요청 처리
- **보호자 연계** · 돌봄 현황 대시보드, 위치 확인과 SOS 알림

`React Native` `Expo` `FastAPI` `PostgreSQL` `Whisper`

### 🛡️ [SafeWay](https://github.com/juuu-sung/SafeWay)
**혼자 걷는 귀갓길에, 안심을 더하다.**

사용자와 보호자를 연결하는 Android 안전 동행 앱입니다.

- **위치 공유** · 실시간 위치와 도보 경로를 보호자 화면에 표시
- **위험 알림** · 경로 이탈 감지와 보호자 알림
- **AI 동행** · 음성 입력과 TTS를 활용한 안심 동행 대화

`Android` `Java` `Node.js` `Firebase FCM` `Kakao Maps`

### 🌏 [발전소 NOx 예측](https://github.com/juuu-sung/IndustryAndCommerce)
**데이터로 살펴보는 대기오염.**

산업통상자원부 공모전 데이터분석 부문 프로젝트입니다.

- **데이터 분석** · 배출량·기상·연료 소비 데이터를 활용한 전처리와 변수 설계
- **예측 모델** · XGBoost·LightGBM 앙상블 회귀 모델
- **활용 방향** · 예측 결과와 LLM을 활용한 대기오염 관리

`Python` `XGBoost` `LightGBM` `Gemini API`

<br />

---

<div align="center">
<sub>작은 불편을 발견하고, 쓸모 있는 서비스로 바꾸는 개발을 합니다.</sub>
</div>
