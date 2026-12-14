# wifiService — 공공 와이파이 위치 조회

서울시 공공 와이파이 정보를 Open API로 받아 DB에 저장하고, 입력한 위치에서 가까운 와이파이를 보여 주는 JSP 웹 앱. 제로베이스 백엔드 스쿨 과제.

## 기능

- 와이파이 정보 가져오기 — 서울 열린데이터광장 Open API 응답을 받아 DB에 저장
- 근처 와이파이 — 입력한 위도 · 경도에서 가까운 순으로 조회(거리 계산 SQL)
- 위치 히스토리 — 조회한 위치를 기록하고 목록으로 보기
- 북마크 — 그룹 추가 · 수정 · 삭제, 와이파이를 그룹에 북마크하고 삭제
- 상세 — 와이파이 한 곳의 정보

## 구성

| 경로 | 내용 |
|---|---|
| `wifi/src/main/java/Service` | API 호출 서블릿, 거리 조회 · 위치 기록 · 북마크 처리 |
| `wifi/src/main/java/dao` | 화면에 넘기는 값 객체 |
| `wifi/src/main/java/Connection` | Open API 호출(OkHttp), JDBC 연결 |
| `wifi/src/main/webapp` | JSP 화면 아홉 개 |

## 기술

Java · JSP · Servlet · JDBC · MySQL · OkHttp · Gson · Maven(WAR)

## 실행

`Connection/ApiConnection.java` 의 `mywifi` 자리에 서울 열린데이터광장 인증키를, `Connection/DBConnection.java` 에 DB 접속 정보를 넣고 WAR 로 빌드해 Tomcat 같은 서블릿 컨테이너에 올린다.
