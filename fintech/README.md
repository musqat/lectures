# fintech — 대출 심사

대출 신청을 받아 Kafka로 심사 요청을 넘기고, 모의 신용 평가 서버의 결과를 저장해 조회하는 Kotlin · Spring Boot 멀티 모듈 실습. 제로베이스 백엔드 스쿨 과제.

## 흐름

1. `api` 가 대출 신청을 받아 주민등록번호를 AES로 암호화해 저장하고, 신청 내용을 Kafka `loan_request` 토픽에 보낸다
2. `consumer` 가 토픽을 읽어 Nginx를 거쳐 `css` 에 심사를 요청하고, 받은 한도 · 금리를 저장한다
3. `css` 는 소득 구간에 따라 한도와 금리를 돌려주는 모의 신용 평가 서버
4. `api` 의 결과 조회는 Redis에 캐시한다

## 모듈

| 모듈 | 내용 |
|---|---|
| `api` | 대출 신청 · 결과 조회 API, AES 암호화, Redis 캐시, Swagger |
| `kafka` | 프로듀서 설정과 토픽 |
| `consumer` | Kafka 소비, 심사 요청, 결과 저장 |
| `css` | 모의 신용 평가 API |
| `domain` | JPA 엔티티와 저장소 |
| `nginx` | `css` 앞 리버스 프록시 |

## 기술

Kotlin · Spring Boot 2.6 · Spring Data JPA · MySQL · Redis · Kafka · Nginx · Docker Compose

## 실행

`docker/` 의 스크립트로 MySQL · Redis 컨테이너와 이미지를 만들고, `docker/docker-compose.yml` 로 ZooKeeper · Kafka와 서비스를 띄운다. 테이블은 `table/create_table.sql`.
