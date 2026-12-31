<div align="center">
데이터 분석 · 백엔드

### 수학적 사고로 데이터의 흐름을 설계하고,<br>그 위에 사용자가 쓰는 서비스를 만드는 이석희입니다




</div>

<br>

## 🛠 기술

| 분야 | 사용해 본 것 |
|:--|:--|
| **언어** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) |
| **분석·ML** | ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-59666C?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-59666C?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square) ![SHAP](https://img.shields.io/badge/SHAP-59666C?style=flat-square) ![Optuna](https://img.shields.io/badge/Optuna-59666C?style=flat-square) |
| **DB** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square) |
| **데이터 파이프라인·MLOps** | ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Spark Streaming](https://img.shields.io/badge/Spark%20Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![HDFS](https://img.shields.io/badge/HDFS-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black) ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) |
| **시각화·BI** | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![seaborn](https://img.shields.io/badge/seaborn-59666C?style=flat-square) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) |
| **백엔드·프론트** | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **인프라·배포** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![AWS EC2](https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white) ![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white) |

<br>

## 📂 프로젝트

### 🏭 Casting Defect Prediction: 주조 불량 예측과 경보
> **2026.11 ~ 2026.12** &nbsp;·&nbsp; 개인 프로젝트 &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/casting-defect-prediction)

주조 공정 기록 73,612건으로 제품이 불량일 확률을 예측하고, 위험하면 경보를 띄웁니다.

- 단순한 모델 넷과 비교해 LightGBM을 골랐고, 불량을 놓치는 비용을 오경보의 10배로 가정해 경보 기준을 정했습니다.
- 설비 대신 시뮬레이터로 데이터를 흘려 보내 수집, 예측, 화면 표시까지 이었습니다.
- **결과:** 마지막 14일의 불량 472건 중 388건(82%)에 경보가 울렸습니다. 전체 경보 중 실제 불량은 55%였습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-59666C?style=flat-square) ![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

### 🔥 Furnace Insight: 고로 센서 점검과 쇳물 규소 추정
> **2026.11 ~ 2026.12** &nbsp;·&nbsp; 개인 프로젝트 &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/furnace-insight)

고로(쇳물을 만드는 로)의 센서 기록으로 쇳물 속 규소 함량을 추정하고, 믿기 어려운 추정은 보류합니다.

- 센서 기록을 시간별로 판정하고, 추정을 보류할 때 함께 확인할 센서를 적었습니다.
- 추정의 평균 오차는 0.0839%p로, 늘 중앙값만 답할 때의 0.0908%p보다 조금 작았습니다.
- **결과:** 시료 6,221건 중 781건(12.6%)을 보류했습니다. 보류하지 않은 추정도 맞다는 보장은 없습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-59666C?style=flat-square) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

---

### ⚙️ Bearing Failure Signs: 베어링 고장 전 진동 변화 분석
> **2026.11 ~ 2026.12** &nbsp;·&nbsp; 개인 프로젝트 &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/bearing-failure-signs)

베어링이 고장 날 때까지 돌린 NASA 공개 진동 기록으로, 손으로 미리 느낄 수 있었는지 따져 봤습니다.

- 진동이 시험 초반의 2배 이상으로 올라 30분 이상 이어지면 느낄 만한 변화로 봤습니다. 2배는 직접 정한 값입니다.
- 같은 축의 건강한 베어링보다 먼저 변했는지를 설정 10가지로 판정했습니다.
- **결과:** 고장 베어링 넷 중 미리 느낄 수 있었다고 확정한 것은 없습니다. 하나는 "없었다"였고, 나머지 셋은 센서나 설정에 따라 갈렸습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)

---

### 🧪 Tennessee Eastman: 현장을 반영하는 데이터 분석
> **2026.12 ~ 진행 중** &nbsp;·&nbsp; 5인 팀(대표) &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/tennessee-eastman-analysis)

화학 공정 시뮬레이터로 모의 공장을 돌려, 8시간 안에 멈출지 예측했습니다.

- **맡은 일:** 모의 운전 4,823회 기록 생성, 정지 예측 모델 학습, 튄 값과 훼손된 기록이 예측에 주는 영향 실험
- 로지스틱 회귀와 LightGBM의 성적이 차이가 없어 더 단순한 로지스틱 회귀를 썼습니다.
- **팀 결과:** 모의 공장의 정지 177회 중 168회(94.9%)는 멈추기 8~4시간 전에 경보가 켜져 있었습니다. 압력 문턱만 써도 91.5%였습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-59666C?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 🏕 Campers: 캠핑 스타일 진단과 캠핑장 추천 서비스
> **2024.06 ~ 2024.08** &nbsp;·&nbsp; 4인 팀 &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/campers)

사용자의 답변으로 캠핑 스타일을 예측하고, 키워드 유사도로 캠핑장을 추천하는 웹 서비스입니다.

- **맡은 일:** 데이터 수집, 백엔드, 프론트
- Google 로그인, JWT 인증, Spring Security 설정을 구현했습니다.
- 즐겨찾기 API, 캠핑장 정보 API, S3 프로필 이미지 업로드를 만들었습니다.
- 배포 후 인증이 유지되지 않는 문제가 생겼습니다. 브라우저 요청과 서버 로그를 대조해 CORS와 쿠키 전달 설정을 점검하고 해결했습니다.

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![AWS S3](https://img.shields.io/badge/AWS%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white)

---

### 🌳 TalentTree: 포트폴리오 작성 웹 서비스
> **2024.05 ~ 2024.06** &nbsp;·&nbsp; 4인 팀 &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/talenttree)

경력, 학력, 자격증, 프로젝트를 등록하면 개인 포트폴리오 페이지를 만들어 주는 서비스입니다.

- **맡은 일:** 로그인과 회원 기능
- BCrypt로 비밀번호를 암호화했습니다.
- 로그인에 여러 번 실패하면 계정을 잠그도록 했습니다.
- 로그인할 때 세션을 새로 발급해 세션 고정 공격을 막았습니다.

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white) ![BCrypt](https://img.shields.io/badge/BCrypt-59666C?style=flat-square)

---

### 🎧 Spotify 데이터 파이프라인
> **2024.05** &nbsp;·&nbsp; 5인 팀 &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/spotify-data-pipeline)

Spotify API로 플레이리스트를 주기적으로 수집해 HDFS에 저장하고, 곡이 Top 20에 드는지 분류했습니다.

- **맡은 일:** Kafka Producer, Spark Streaming 처리와 HDFS 저장, Flask·APScheduler로 수집 자동화
- **팀 결과:** XGBoost 정확도 87.5%(기준 모델 71.4%)

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Spark Streaming](https://img.shields.io/badge/Spark%20Streaming-E25A1C?style=flat-square&logo=apachespark&logoColor=white) ![HDFS](https://img.shields.io/badge/HDFS-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)

---

### 🫀 Heart Disease Prediction: 심장질환 분류 모델 비교
> **대학 데이터마이닝 과제** &nbsp;·&nbsp; 3인 팀(조장) &nbsp;·&nbsp; [저장소 →](https://github.com/seokkies/Heart_Disease_Prediction)

심장질환 데이터(918건)로 SVM, Random Forest, Boosting을 만들어 비교했습니다.

- **맡은 일:** 탐색적 분석, 시각화, Random Forest 모델과 10-fold 교차검증 튜닝
- **결과:** Random Forest AUC 0.893. 최종적으로는 그리드 서치로 튜닝한 Boosting이 AUC 0.946으로 가장 좋았습니다.

![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![randomForest](https://img.shields.io/badge/randomForest-59666C?style=flat-square) ![gbm](https://img.shields.io/badge/gbm-59666C?style=flat-square) ![caret](https://img.shields.io/badge/caret-59666C?style=flat-square) ![ROC/AUC](https://img.shields.io/badge/ROC%2FAUC-59666C?style=flat-square)

<br>

## 🧭 경력과 학력

| 기간 | 소속 | 내용 |
|:--|:--|:--|
| 2026.11 ~ 진행 중 | **포스코인재창조원** | 설비고장을 예측하는 데이터분석 |
| 2024 | **플레이데이터** | 빅데이터 기반 지능형 SW 및 MLOps 개발자 과정 수료 (960시간) |
| 2024 | **숭실대학교** | 수학과 졸업, 정보통계·보험수리학 복수전공 |
| 2018 ~ 2023 | **한국마사회 구리지사** | IT 관리<br>· 자율발매기 유지보수, 네트워크와 IT 자산 관리, 장애 대응을 맡았습니다.<br>· 고객 이용 개선에 기여한 공로로 회장 표창을 받았습니다. |

<br>

## 📜 자격

![SQLD](https://img.shields.io/badge/SQLD-0A66C2?style=for-the-badge) ![ADsP](https://img.shields.io/badge/ADsP-0A66C2?style=for-the-badge) ![사회조사분석사 2급](https://img.shields.io/badge/사회조사분석사%202급-0A66C2?style=for-the-badge) ![빅데이터분석기사](https://img.shields.io/badge/빅데이터분석기사-0A66C2?style=for-the-badge)
