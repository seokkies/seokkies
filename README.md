# 안녕하세요, 이석희입니다

수학과 통계를 전공했고, 데이터를 모으고 다듬어 실제 서비스에 연결하는 일을 합니다.
한국마사회에서 7년간 발매 시스템과 네트워크를 운영했습니다. 그 경험 덕분에 문제가 생기면 로그와 요청 흐름을 따라가며 원인을 좁혀 가는 습관이 있습니다.

- 지금 하는 일: 제조 설비 고장 예측 데이터 분석 교육(포스코 뉴딜 4기) 수강 중
- 블로그: [velog.io/@seokkies](https://velog.io/@seokkies/posts)

## 기술

| 분야 | 사용해 본 것 |
|---|---|
| 데이터 분석 | Python(pandas, NumPy, scikit-learn, XGBoost), R(randomForest, gbm, e1071, caret), SQL |
| 백엔드 | Java, Spring Boot, JPA, Spring Security, JWT, Thymeleaf, MySQL·MariaDB |
| 데이터 엔지니어링 | Kafka, Spark Streaming, HDFS, Airflow, Flask·APScheduler |
| 프론트·배포 | React, AWS(EC2, S3), GitHub Actions |

## 프로젝트

### Campers: 캠핑 스타일 진단과 캠핑장 추천 서비스
2024.06 ~ 2024.08 · 4인 팀 · [저장소](https://github.com/seokkies/DE30-final-1)

사용자의 답변으로 캠핑 스타일을 예측하고, 키워드 유사도로 캠핑장을 추천하는 웹 서비스입니다.

- 맡은 일: 데이터 수집, 백엔드, 프론트
- Google 로그인, JWT 인증, Spring Security 설정을 구현했습니다.
- 즐겨찾기 API, 캠핑장 정보 API, S3 프로필 이미지 업로드를 만들었습니다.
- 배포 후 인증이 유지되지 않는 문제가 생겼습니다. 브라우저 요청과 서버 로그를 대조해 CORS와 쿠키 전달 설정을 점검하고 해결했습니다.

`Spring Boot` `JPA` `Spring Security` `JWT` `React` `AWS S3`

### Heart Disease Prediction: 심장질환 분류 모델 비교
대학 데이터마이닝 과제 · 3인 팀(조장) · [저장소](https://github.com/seokkies/Heart_Disease_Prediction)

심장질환 데이터(918건)로 SVM, Random Forest, Boosting을 만들어 비교했습니다.

- 맡은 일: 탐색적 분석, 시각화, Random Forest 모델과 10-fold 교차검증 튜닝
- 결과: Random Forest AUC 0.893. 최종적으로는 그리드 서치로 튜닝한 Boosting이 AUC 0.946으로 가장 좋았습니다.

`R` `randomForest` `gbm` `caret` `ROC/AUC`

### TalentTree: 포트폴리오 작성 웹 서비스
2024.05 ~ 2024.06 · 4인 팀 · [저장소](https://github.com/seokkies/DE30-3nd-3)

경력, 학력, 자격증, 프로젝트를 등록하면 개인 포트폴리오 페이지를 만들어 주는 서비스입니다.

- 맡은 일: 로그인과 회원 기능
- BCrypt로 비밀번호를 암호화했습니다.
- 로그인에 여러 번 실패하면 계정을 잠그도록 했습니다.
- 로그인할 때 세션을 새로 발급해 세션 고정 공격을 막았습니다.

`Spring Boot` `Thymeleaf` `MariaDB` `BCrypt`

### Spotify 데이터 파이프라인
2024.05 · 5인 팀 · [저장소](https://github.com/seokkies/DE30-2nd-2)

Spotify API로 플레이리스트를 주기적으로 수집해 HDFS에 저장하고, 곡이 Top 20에 드는지 분류했습니다.

- 맡은 일: Kafka Producer, Spark Streaming 처리와 HDFS 저장, Flask·APScheduler로 수집 자동화
- 팀 결과: XGBoost 정확도 87.5%(기준 모델 71.4%)

`Kafka` `Spark Streaming` `HDFS` `Flask` `XGBoost`

### 설비 고장 예측 데이터 분석 (진행 중)
2026.11 ~ · [저장소](https://github.com/seokkies/data-analysis-04)

프레스, 유압, 열처리, C-MAPSS 같은 제조 센서 데이터로 결측치와 이상치를 탐지하는 실습을 하고 있습니다. 고장 예측 모델은 앞으로 이 저장소에 추가할 예정입니다.

`Python` `pandas` `NumPy`

## 경력과 학력

- **한국마사회 구리지사**, IT 관리 (2016 ~ 2023)
  - 자율발매기 유지보수, 네트워크와 IT 자산 관리, 장애 대응을 맡았습니다.
  - 고객 이용 개선에 기여한 공로로 회장 표창을 받았습니다.
- **플레이데이터**, 빅데이터 기반 지능형 SW 및 MLOps 개발자 과정 수료 (2024, 960시간)
- **숭실대학교**, 수학과 졸업, 정보통계·보험수리학 복수전공 (2024)

## 자격

SQLD · ADsP · 사회조사분석사 2급
