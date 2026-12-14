# Lectures

강의를 들으며 만든 실습 코드 모음. 폴더마다 따로 실행하는 프로젝트이고, 자세한 내용은 폴더 안 README에 있다.

## 제로베이스 백엔드 실습

| 폴더 | 내용 | 기술 |
|---|---|---|
| [Account](./Account) | 계좌 생성 · 해지 · 거래 API | Spring Boot 2.6 · JPA · H2 · Redis · JUnit 5 · Mockito |
| [Weather](./Weather) | OpenWeatherMap 연동 날씨 조회 API | Spring Boot 3 · JPA · MySQL · Swagger |
| [Dividends](./Dividends) | Yahoo Finance 배당금 스크래핑 API | Spring Boot 3 · Jsoup · Spring Security · JWT · Redis |
| [Store](./Store) | 가게 등록 · 예약 · 리뷰 서비스 | Spring Boot 3 · JPA · MySQL · JWT · Swagger |
| [Commerce](./Commerce) | 셀러와 구매자를 잇는 커머스 API(회원 · 장바구니 · 주문, 멀티 모듈) | Spring Boot · JPA · QueryDSL · MySQL · Redis · OpenFeign · Mailgun |
| [fastlms](./fastlms) | 학습 관리 시스템(강의 개설 · 수강 신청 · 메일 인증) | Spring Boot 2.5 · Thymeleaf · MyBatis · MariaDB · Spring Security |
| [wifiService](./wifiService) | 서울시 공공 와이파이 위치 조회 웹 앱(Open API 저장 · 가까운 순 조회 · 북마크) | JSP · Servlet · JDBC · MySQL · OkHttp · Gson |
| [fintech](./fintech) | 대출 신청 · 심사 결과 API, 심사 요청을 Kafka로 넘기는 멀티 모듈 | Kotlin · Spring Boot 2.6 · JPA · MySQL · Redis · Kafka · Nginx · Docker |
| [Recruitment](./Recruitment) | 채용 공고 · 이력서 · 지원 API | Spring Boot 3.4 · JPA · H2 |

## MSA

| 폴더 | 내용 | 기술 |
|---|---|---|
| [MicroService](./MicroService) | accounts · cards · loans 서비스로 나눈 마이크로서비스 실습, 단계마다 section 폴더 | Spring Cloud Config · Eureka · Gateway · Resilience4j · Keycloak · Kafka · Prometheus · Grafana · Kubernetes · Helm |

## LLM

| 폴더 | 내용 | 기술 |
|---|---|---|
| [LangChain-Udemy-Course](./LangChain-Udemy-Course) | LangChain 강의 실습 — 프롬프트 · 체인 · 메모리 · tool calling · RAG · 에이전트 · LangSmith | Python · LangChain · OpenAI API · FAISS · pgvector |

## 프론트엔드 · 모바일

| 폴더 | 내용 | 기술 |
|---|---|---|
| [learn-nextjs14](./learn-nextjs14) | 노마드코더 NextJS 강의 실습, App Router 영화 앱 | Next.js 14 · React 18 · TypeScript |
| [Flutter_Projects](./Flutter_Projects) | Flutter & Dart 강의 실습 앱 여덟 개 | Flutter · Riverpod · Firebase · sqflite |

## Python

| 폴더 | 내용 | 기술 |
|---|---|---|
| [Python/Basic](./Python/Basic) | Python 기초 문법 정리 | Python |
| [Python/PythonProjects](./Python/PythonProjects) | FastAPI 실습 — Books API 둘, TodoApp(JWT 인증 · 관리자 역할 · 마이그레이션 · 테스트) | FastAPI · SQLAlchemy · Alembic · SQLite · pytest |
