# CampFlow Backend

부트캠프 운영에 필요한 출결, 전자결재, 상담, 공지, 팀 편성, 제출물 관리를 한곳에서 처리하는 운영 플랫폼의 백엔드 서버입니다.
훈련생, 강사, 매니저가 역할에 맞는 기능을 사용하며, Google Sheets·Notion·Sendbird·Gemini와 연동합니다.

- 서비스: <https://campflow.co.kr>
- API 문서(로컬): <http://localhost:8080/swagger-ui.html>

## 목차

- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [아키텍처](#아키텍처)
- [핵심 구현](#핵심-구현)
- [시작하기](#시작하기)
- [환경 변수](#환경-변수)
- [테스트](#테스트)
- [배포와 모니터링](#배포와-모니터링)
- [협업 규칙](#협업-규칙)
- [팀원](#팀원)

## 주요 기능

| 영역 | 기능 | 패키지 |
|---|---|---|
| 인증·사용자 | JWT 로그인/재발급/로그아웃, 엑셀·CSV 일괄 등록, 프로필, 제적·자퇴 처리 | `auth`, `user`, `security` |
| 부트캠프 | 과정 정보, 출결 정책과 단위기간 설정, 설정 변경 이력 | `bootcamp` |
| 출결 | 월별 캘린더, 누적 통계, 잔여 휴가·병결, 위험군 대시보드, Google Sheets 동기화 | `attendance` |
| 전자결재 | 휴가·구매 신청, 확인/승인/반려, 전자서명, PDF 생성, 예산 시트 동기화 | `approval` |
| 상담 | 상담 가능 시간 등록, 신청, 상담 기록 저장, AI 요약 | `consultation` |
| 공지·캘린더 | 공지와 첨부파일, 확인 처리, AI 일정 추출 후 캘린더 등록 | `notice`, `calendar` |
| 팀 | 기간별 팀 편성, 변경 이력, Notion 페이지·Sendbird 채널 자동 연동 | `team` |
| 제출물·평가·설문 | 제출함, 제출 이력, 평가 시트 동기화, Google Forms 설문 | `submissionbox`, `submission`, `evaluation`, `survey` |
| 채팅·알림 | Sendbird 채팅, 답글, 검색, 첨부파일, SSE 실시간 알림 | `chat`, `notification` |
| AI 비서 | 오늘의 브리핑, 자연어로 조회와 결재를 처리하는 챗봇, AI 사용량 대시보드 | `aiassistant`, `chatbot`, `ai` |
| 기타 | 할 일 모아보기, 공간별 현재 위치, 감사 로그 | `todo`, `space`, `auditlog` |

사용자 역할은 `STUDENT`(훈련생), `INSTRUCTOR`(강사), `MANAGER`(매니저) 세 가지입니다.

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어·프레임워크 | Java 17, Spring Boot 4.0.7, Spring Security, Spring Data JPA, Querydsl 5 |
| 데이터 | MySQL, Flyway, Redis 7, Redisson |
| 안정성 | Resilience4j Circuit Breaker |
| 외부 연동 | Gemini, Sendbird, Notion, Google Sheets·Forms·Drive, AWS S3 |
| 문서 처리 | Thymeleaf + OpenHTMLtoPDF, Apache POI, Commons CSV |
| 모니터링 | Micrometer, Prometheus, Grafana, Loki, Promtail, CloudWatch |
| 테스트 | JUnit 5, k6 |
| 배포 | Docker, AWS ECR |
| AIOps 중계 서버 | Node.js, Express |

## 아키텍처

도메인별로 패키지를 나누고, 각 도메인 안에서 헥사고날 아키텍처를 따릅니다.
다른 도메인이나 외부 API에 접근할 때는 주로 `port` 인터페이스를 거치고, 구현은 `infrastructure`에 둡니다.

```text
{domain}
├── presentation      # Controller, 요청/응답 DTO
├── application       # UseCase, Service, Command/Query, Port
├── domain            # 도메인 모델, Repository 인터페이스
└── infrastructure    # JPA, 외부 API 어댑터, 스케줄러
```

```mermaid
flowchart LR
    Client[웹 클라이언트] -->|REST / SSE| App[CampFlow API]
    App --> MySQL[(MySQL)]
    App --> Redis[(Redis)]
    App --> S3[AWS S3]
    App --> Gemini
    App --> Notion
    App --> Google[Google Sheets / Forms]
    App <-->|API / Webhook| Sendbird
    Prometheus -->|메트릭 수집| App
    Promtail -->|로그 전송| Loki
    Prometheus --> Grafana
    Loki --> Grafana
    Grafana -->|알럿| Relay[aiops-relay]
    Relay --> Slack
    Relay --> Sendbird
```

### 디렉터리 구조

```text
.
├── src/main/java/com/ohgiraffer   # 도메인 패키지와 공통 모듈(global, security)
├── src/main/resources
│   ├── db/migration               # Flyway 마이그레이션 (common, be1~be5)
│   ├── db/seed                    # 반복 실행 시드 데이터
│   └── templates                  # PDF·대시보드·엑셀 템플릿
├── aiops-relay                    # 장애 분석·승인 중계 서버
├── docker                         # 모니터링 도구 설정
├── k6                             # 부하 테스트 스크립트와 결과
└── docker-compose*.yml            # 로컬 / 백엔드 배포 / 모니터링
```

## 핵심 구현

### 외부 API 장애 격리

Gemini, Sendbird, Notion 호출에 용도별 Circuit Breaker를 적용했습니다. 브리핑, 챗봇, 상담 요약은 같은 Gemini를 쓰지만 서킷을 분리해 한 기능의 장애가 다른 기능으로 번지지 않게 했습니다. 설정은 [`application-resilience4j.yaml`](src/main/resources/application-resilience4j.yaml)에 있습니다.

### Outbox 기반 팀 연동

팀 편성을 저장하면 커밋 이후에 Notion 페이지와 Sendbird 채널을 동기화합니다. 실패한 작업은 `team_outbox`에 남고 스케줄러가 다시 처리합니다.

### 분산락과 요청 제한

- `@DistributedLock`: Redisson 락을 얻은 뒤 트랜잭션을 실행하고, 커밋이 끝나면 락을 해제합니다. 브리핑 생성과 팀 기간 변경 등에 사용합니다.
- `@RateLimited`: Redis Sorted Set 기반 슬라이딩 윈도 방식입니다. Google Sheets 동기화를 사용자별 60초에 10회로 제한합니다.

### 캐시 스탬피드 방지

출결 대시보드와 목록은 날짜별 키로 Redis에 캐싱합니다. 캐시가 비었을 때 요청이 DB로 한꺼번에 몰리지 않도록 락을 얻은 뒤 캐시를 다시 확인합니다. 이 락은 JVM 단위이므로 서버를 여러 대로 늘리면 인스턴스마다 한 번씩 재계산할 수 있습니다.

캐시 미스가 계속되는 상황을 k6로 측정한 결과입니다.

| 지표 | 락 적용 전 | 락 적용 후 |
|---|---:|---:|
| 요청 실패율 | 32.94% | 0.00% |
| 평균 응답 시간 | 280.17ms | 230.66ms |
| p95 응답 시간 | 601.68ms | 472.19ms |

원본: [적용 전](k6/results/before-nolock-sustained-miss-summary.md) · [적용 후](k6/results/after-lock-sustained-miss-summary.md)

### 감사 로그와 개인정보 보호

- 결재 처리와 사용자 상태 변경은 `@Audited`로 기록합니다. 각 로그가 이전 로그의 해시를 포함하는 해시 체인 구조이며, 매일 새벽 4시에 위변조 여부를 검증합니다.
- 상담 기록은 AES로 암호화해 저장합니다.

### SSE 인증

`EventSource`는 `Authorization` 헤더를 보낼 수 없어, 액세스 토큰 대신 30초 동안 한 번만 쓸 수 있는 티켓으로 구독을 인증합니다.

### AI 챗봇

Gemini Function Calling으로 제출물, 결재, 공지, 상담, 출결, 팀 정보를 조회합니다. 대화로 휴가를 신청하거나 결재를 확인·승인·반려할 수도 있습니다.

### AIOps

`aiops-relay`가 Grafana와 CloudWatch 알럿을 받아 Loki 로그를 모으고, Gemini로 원인을 분석해 Slack에 알립니다. 조치는 위험도에 따라 나뉩니다.

| 위험도 | 처리 방식 |
|---|---|
| LOW | 자동 실행 |
| MEDIUM | 1인 승인 |
| HIGH | 팀 승인 |

설치와 설정 방법은 [aiops-relay/README.md](aiops-relay/README.md)를 참고하세요.

## 시작하기

### 준비물

- JDK 17
- MySQL 8
- Docker (Redis 실행용)

### 1. 저장소 받기

```bash
git clone https://github.com/Ohgiraffer/Ohgiraffer_BE.git
cd Ohgiraffer_BE
```

### 2. 데이터베이스 만들기

MySQL은 `docker-compose.yml`에 포함되어 있지 않으므로 직접 준비합니다.

```sql
CREATE DATABASE campflow CHARACTER SET utf8mb4;
CREATE USER 'campflow'@'localhost' IDENTIFIED BY '<비밀번호>';
GRANT ALL PRIVILEGES ON campflow.* TO 'campflow'@'localhost';
```

테이블은 애플리케이션을 시작할 때 Flyway가 만듭니다.

> [!WARNING]
> `db/seed/be3`의 시드 SQL은 `campflow.users`의 데이터를 **모두 삭제한 뒤** 더미 계정을 넣습니다.
> 처음 실행할 때와 시드 파일이 바뀔 때마다 실행되므로, 보존할 데이터가 있는 DB에는 연결하지 마세요.

### 3. `.env` 작성

프로젝트 루트에 `.env`를 만듭니다. 아래는 외부 연동 없이 서버를 띄우기 위한 예시입니다.

```dotenv
MYSQL_PASSWORD=<비밀번호>

# Google 연동을 쓰지 않을 때
GOOGLE_SHEETS_ENABLED=false
GOOGLE_FORMS_ENABLED=false

# 기본값이 없어 반드시 필요. 실제 값이 아니면 해당 기능은 동작하지 않음
SENDBIRD_APP_ID=dummy
SENDBIRD_API_TOKEN=dummy
GEMINI_API_KEY=dummy
NOTION_API_TOKEN=dummy
NOTION_DATA_SOURCE_ID=dummy
NOTION_TEMPLATE_ID=dummy
```

### 4. 실행

```bash
docker compose up -d      # Redis
./gradlew bootRun         # Windows: .\gradlew.bat bootRun
```

<http://localhost:8080/actuator/health>에서 상태를 확인합니다.

## 환경 변수

| 변수 | 설명 | 기본값 |
|---|---|---|
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE` | MySQL 접속 정보 | `localhost`, `3306`, `campflow` |
| `MYSQL_USERNAME`, `MYSQL_PASSWORD` | MySQL 계정 | `campflow`, 로컬용 기본값 |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Redis 접속 정보 | `localhost`, `6379`, 없음 |
| `JWT_SECRET` | JWT 서명 키 | 개발용 기본값 |
| `JWT_ACCESS_VALIDITY`, `JWT_REFRESH_VALIDITY` | 토큰 유효 시간(ms) | 1시간, 14일 |
| `COOKIE_SECURE`, `COOKIE_DOMAIN` | 리프레시 토큰 쿠키 설정 | `false`, 없음 |
| `AES_SECRET_KEY` | 상담 기록 암호화 키 | 개발용 기본값 |
| `AUDIT_HASH_SECRET_KEY` | 감사 로그 서명 키 | 개발용 기본값 |
| `ADMIN_INTERNAL_TOKEN` | 내부 관리 API 토큰 | 개발용 기본값 |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 접근 키 | `dummy` |
| `SENDBIRD_APP_ID`, `SENDBIRD_API_TOKEN` | Sendbird 인증 정보 | **필수** |
| `GEMINI_API_KEY` | Gemini API 키 | **필수** |
| `GEMINI_MODEL`, `GEMINI_TIMEOUT_SECONDS` | Gemini 모델, 제한 시간(초) | `gemini-3.6-flash`, `90` |
| `NOTION_API_TOKEN`, `NOTION_DATA_SOURCE_ID`, `NOTION_TEMPLATE_ID` | Notion 연동 정보 | **필수** |
| `CHATBOT_BOT_CALLBACK_URL`, `CHATBOT_BOT_TOKEN` | 챗봇 웹훅 주소, 봇 토큰 | 없음 |
| `GOOGLE_SHEETS_ENABLED` | Google Sheets 사용 여부 | `true` |
| `GOOGLE_SHEETS_CREDENTIALS_LOCATION` | 서비스 계정 키 경로. Sheets를 켜면 필수 | 없음 |
| `GOOGLE_FORMS_ENABLED` | Google Forms 사용 여부 | `false` |
| `GOOGLE_FORMS_OAUTH_CREDENTIALS_LOCATION`, `GOOGLE_FORMS_TOKEN_DIRECTORY` | OAuth 클라이언트 파일과 토큰 저장 경로 | 없음 |

운영 환경에서는 개발용 기본값이 있는 키를 반드시 새 값으로 바꾸세요. 전체 설정은 [`application.yaml`](src/main/resources/application.yaml)에서 볼 수 있습니다.

## 테스트

```bash
./gradlew test
```

`OhgirafferApplicationTests`는 전체 컨텍스트를 띄우므로 MySQL, Redis, 환경 변수가 필요합니다. Google 연결 테스트는 별도 인증 정보가 있어야 합니다.

특정 도메인만 실행할 수도 있습니다.

```bash
./gradlew test --tests "com.ohgiraffer.notice.*"
```

부하 테스트는 매니저·강사 계정의 액세스 토큰을 넣어 실행합니다.

```bash
k6 run \
  -e BASE_URL=http://localhost:8080 \
  -e TOKEN_MANAGER1=<토큰> \
  -e TOKEN_INSTRUCTOR1=<토큰> \
  -e TOKEN_INSTRUCTOR2=<토큰> \
  k6/scripts/01-dashboard-cache-spike.js
```

## 배포와 모니터링

| 파일 | 구성 |
|---|---|
| `docker-compose.yml` | 로컬 개발용 Redis |
| `docker-compose-backend.yml` | ECR 이미지로 실행하는 앱, Redis, Promtail |
| `docker-compose-monitor.yml` | Prometheus, Loki, Promtail, Grafana |

```bash
# 백엔드 서버
docker compose -f docker-compose-backend.yml up -d

# 모니터링 서버
docker compose -f docker-compose-monitor.yml up -d
```

- 백엔드 배포 시 DB 접속 정보는 `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`로 전달하고, 이미지 경로는 `ECR_REGISTRY`, `ECR_REPOSITORY`로 지정합니다.
- 홈 디렉터리에 `ohgiraffer-sheets-key.json`, `ohgiraffer-forms-oauth-client.json`, `forms-tokens/`가 있어야 컨테이너가 시작됩니다.
- Prometheus 수집 대상은 `docker/prometheus/prometheus.yml`에서 환경에 맞게 바꿉니다.

## 협업 규칙

- 기본 브랜치는 `develop`이며, `feature/{이름}-{기능}` 브랜치에서 작업한 뒤 PR을 올립니다.
- 커밋 메시지는 `[FEATURE]`, `[UPDATE]`, `[BUGFIX]` 같은 태그로 시작합니다.
- 이슈와 PR은 `.github`의 템플릿을 사용하고, CodeRabbit이 PR을 자동으로 리뷰합니다.
- DB 스키마는 직접 바꾸지 않고 `VyyyyMMdd_HHmm__설명.sql` 형식의 마이그레이션 파일을 추가합니다. 이미 적용된 파일은 수정하지 않습니다.

## 팀원

[@sooyoung0927](https://github.com/sooyoung0927) · [@imnotquaso](https://github.com/imnotquaso) · [@030clin](https://github.com/030clin) · [@JISEOKBEOM](https://github.com/JISEOKBEOM) · [@pjm0202](https://github.com/pjm0202)
