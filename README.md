<div>

# CampFlow Backend

**부트캠프 운영 업무를 한곳에서 처리하는 플랫폼의 백엔드 서버**

[주요 기능](#-주요-기능) · [아키텍처](#-아키텍처) · [보안](#-보안) · [관측](#-관측) · [핵심 구현](#-핵심-구현) · [시작하기](#-시작하기)

</div>

<br>

## 📌 주요 기능

사용자는 **훈련생**, **강사**, **매니저**이며, 역할에 맞는 기능을 사용합니다.

| 영역 | 기능 |
|---|---|
| **인증·사용자** | JWT 로그인, 일괄 등록(엑셀·CSV), 프로필, 제적·자퇴 처리 |
| **부트캠프·출결** | 과정 설정, 출결 정책, 통계, 위험군, 시트 동기화 |
| **전자결재** | 휴가·구매 신청, 승인·반려, 전자서명, PDF |
| **상담** | 시간 등록, 신청, 기록 저장, AI 요약 |
| **팀** | 기간별 편성, 이력, Notion·Sendbird 자동 연동 |
| **공지·캘린더** | 첨부파일, 확인 처리, AI 일정 추출 |
| **제출물·평가·설문** | 제출함, 제출 이력, 평가 시트, Google Forms |
| **채팅·알림** | Sendbird 채팅, 검색, 실시간 알림(SSE) |
| **AI 비서** | 오늘의 브리핑, 챗봇, AI 사용량 대시보드 |

<br>

## 🛠 기술 스택

| 구분 | 사용 기술 |
|---|---|
| **Backend** | Java 17, Spring Boot 4.0.7, Spring Security, JPA, Querydsl 5 |
| **Data** | MySQL, Flyway, Redis 7, Redisson |
| **Stability** | Resilience4j |
| **External** | Gemini, Sendbird, Notion, Google Sheets·Forms·Drive, AWS S3 |
| **Document** | Thymeleaf, OpenHTMLtoPDF, Apache POI, Commons CSV |
| **Monitoring** | Micrometer, Prometheus, Grafana, Loki, Promtail, CloudWatch |
| **Test·Deploy** | JUnit 5, k6, Docker, AWS ECR |
| **AIOps** | Node.js, Express |

<br>

## 🏗 아키텍처

```mermaid
flowchart LR
    Client[웹 클라이언트] -->|REST / SSE| App[CampFlow API]
    App --> MySQL[(MySQL)]
    App --> Redis[(Redis)]
    App --> S3[AWS S3]
    App --> External[Gemini / Notion / Google]
    App <-->|API / Webhook| Sendbird
    Prometheus -->|메트릭 수집| App
    Promtail -->|로그 전송| Loki
    Prometheus --> Grafana
    Loki --> Grafana
    Grafana -->|알럿| Relay[aiops-relay]
    Relay --> Slack
    Relay --> Sendbird
```

도메인별로 패키지를 나누고, 각 도메인은 **헥사고날 아키텍처**를 따릅니다.

```text
{domain}
├── presentation      # Controller, 요청/응답 DTO
├── application       # UseCase, Service, Port
├── domain            # 도메인 모델, Repository 인터페이스
└── infrastructure    # JPA, 외부 API 어댑터, 스케줄러
```

<br>

## 🔒 보안

**STRIDE**로 약 60개의 위협 시나리오를 도출하고, **DREAD**로 우선순위를 정해 대응했습니다.

| 위협 | 대응 |
|---|---|
| **로그인 무차별 대입** | 10분 안에 5회 실패하면 계정 15분 잠금 |
| **결재 처리 부인·조작** | 해시 체인 감사 로그 |
| **동기화 대량 요청** | 슬라이딩 윈도 요청 제한 |
| **민감정보 유출** | 상담 기록·AI 요약 암호화, 비밀번호 bcrypt |
| **권한 없는 접근** | `@PreAuthorize` 역할 기반 접근 제어 |

<br>

### 인증·인가

- 요청마다 DB에서 역할과 상태를 다시 조회해, 권한 변경이 다음 요청부터 반영됩니다.
- 로그아웃한 토큰은 블랙리스트로 차단합니다.
- SSE 구독은 30초 동안 한 번만 쓸 수 있는 티켓으로 인증합니다.

<br>

### 감사 로그

- `@Audited`를 붙이면 결재 처리와 사용자 상태 변경이 기록됩니다.
- 각 로그가 이전 로그의 해시를 포함합니다.
- 매일 새벽 4시에 체인을 다시 계산해 위변조를 탐지합니다.

<br>

### 요청 제한·암호화

- `@RateLimited`: 출결·평가·예산의 시트 동기화를 합쳐 사용자별 60초에 10회로 제한합니다.
- 상담 기록과 AI 요약은 AES-128 GCM으로 암호화해 저장합니다.

> **남은 과제**: 로그인 제한이 계정 단위라서, 여러 계정을 돌아가며 시도하는 공격은 막지 못합니다.

<br>

## 🔭 관측

문제가 생겼을 때 **원인을 빨리 찾는 것**을 목표로 했습니다.

| 대상 | 방법 |
|---|---|
| **요청 추적** | 요청마다 `traceId` 발급, 응답 헤더 `X-Trace-Id`로 반환 |
| **계층별 흐름** | AOP로 진입·종료·예외와 소요 시간 기록 |
| **서비스 지표** | AOP로 실행 시간과 실패 횟수 자동 수집 |
| **직접 지표** | `CampFlowMetrics`로 Counter, Gauge 등 기록 |
| **AI 사용량** | 기능별 호출, 토큰, 실패 원인 대시보드 |

- 계층 흐름 로그는 `DEBUG` 레벨이며, `domain` 계층은 제외합니다.
- 메트릭 이름: `campflow.{도메인}.{클래스}.{메서드}.duration` / `.failed`

<br>

### AI 사용량 대시보드

AI 기능이 실패했을 때 **코드 문제인지 토큰 부족인지** 바로 구분할 수 있습니다.

- 실패 원인을 `RATE_LIMIT`, `AUTH_INVALID`, `BAD_REQUEST` 등으로 분류합니다.
- 별도 도구 없이 백엔드에서 화면을 제공합니다.
- 사용 로그는 30일 보관 후 자동 삭제합니다.

<br>

### AIOps

> **Grafana·CloudWatch 알럿** → **Loki 로그 수집** → **Gemini 원인 분석** → **Slack 알림**

| 위험도 | 조치 방식 |
|---|---|
| LOW | 자동 실행 |
| MEDIUM | 1인 승인 |
| HIGH | 팀 승인 |

설정 방법: [aiops-relay/README.md](aiops-relay/README.md)

<br>

## 💡 핵심 구현

### 외부 API 장애 격리

Gemini, Sendbird, Notion에 용도별 Circuit Breaker를 적용해, 한 기능의 장애가 다른 기능으로 번지지 않게 했습니다.

<br>

### Outbox 기반 팀 연동

팀 편성이 커밋되면 Notion과 Sendbird를 동기화합니다.<br>
실패한 작업은 `team_outbox`에 남고 스케줄러가 다시 처리합니다.

<br>

### 분산락

`@DistributedLock`으로 Redisson 락을 얻은 뒤 트랜잭션을 실행하고, 커밋 후 해제합니다.

<br>

### 캐시 스탬피드 방지

출결 캐시가 비면 락을 얻은 뒤 다시 확인해, 요청이 DB로 몰리지 않게 합니다.

| k6 측정 | 락 적용 전 | 락 적용 후 |
|---|---:|---:|
| 요청 실패율 | 32.94% | **0.00%** |
| 평균 응답 시간 | 280.17ms | **230.66ms** |
| p95 응답 시간 | 601.68ms | **472.19ms** |

측정 원본: [적용 전](k6/results/before-nolock-sustained-miss-summary.md) · [적용 후](k6/results/after-lock-sustained-miss-summary.md)

<br>

## 🚀 시작하기

**준비물**: JDK 17, MySQL 8, Docker

> [!WARNING]
> **시드가 `campflow.users`를 모두 삭제하고 더미 계정을 넣습니다.**<br>
> 접속 DB를 바꿔도 `USE campflow`가 고정되어 있습니다. 보존할 데이터가 있는 DB에는 연결하지 마세요.

### 1. 저장소와 DB 준비

```bash
git clone https://github.com/Ohgiraffer/Ohgiraffer_BE.git
cd Ohgiraffer_BE
```

```sql
CREATE DATABASE campflow CHARACTER SET utf8mb4;
CREATE USER 'campflow'@'localhost' IDENTIFIED BY '<비밀번호>';
GRANT ALL PRIVILEGES ON campflow.* TO 'campflow'@'localhost';
```

### 2. `.env` 작성

```dotenv
MYSQL_PASSWORD=<비밀번호>

# 필수. changeme 불가 (생성: openssl rand -hex 32)
ADMIN_INTERNAL_TOKEN=<생성한 토큰>

GOOGLE_SHEETS_ENABLED=false
GOOGLE_FORMS_ENABLED=false

# 필수. dummy 값이면 해당 기능은 동작하지 않음
SENDBIRD_APP_ID=dummy
SENDBIRD_API_TOKEN=dummy
GEMINI_API_KEY=dummy
NOTION_API_TOKEN=dummy
NOTION_DATA_SOURCE_ID=dummy
NOTION_TEMPLATE_ID=dummy
```

### 3. 실행

```bash
docker compose up -d      # Redis
./gradlew bootRun         # Windows: .\gradlew.bat bootRun
```

- 상태 확인: <http://localhost:8080/actuator/health>
- API 문서: <http://localhost:8080/swagger-ui.html>
- 테스트: `./gradlew test` (MySQL, Redis, 환경 변수 필요)

<br>

<details>
<summary><b>환경 변수 더 보기</b></summary>

<br>

| 변수 | 설명 | 기본값 |
|---|---|---|
| `MYSQL_HOST`, `MYSQL_PORT`, `MYSQL_DATABASE` | MySQL 접속 | `localhost`, `3306`, `campflow` |
| `MYSQL_USERNAME`, `MYSQL_PASSWORD` | MySQL 계정 | `campflow`, 로컬용 기본값 |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` | Redis 접속 | `localhost`, `6379`, 없음 |
| `JWT_SECRET` | JWT 서명 키 | 개발용 기본값 |
| `JWT_ACCESS_VALIDITY`, `JWT_REFRESH_VALIDITY` | 토큰 유효 시간(ms) | 1시간, 14일 |
| `COOKIE_SECURE`, `COOKIE_DOMAIN` | 쿠키 설정 | `false`, 없음 |
| `AES_SECRET_KEY` | 암호화 키 (16바이트) | 개발용 기본값 |
| `AUDIT_HASH_SECRET_KEY` | 감사 로그 서명 키 | 개발용 기본값 |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 접근 키 | `dummy` |
| `GEMINI_MODEL`, `GEMINI_TIMEOUT_SECONDS` | Gemini 모델, 제한 시간(초) | `gemini-3.6-flash`, `90` |
| `CHATBOT_BOT_CALLBACK_URL`, `CHATBOT_BOT_TOKEN` | 챗봇 웹훅 | 없음 |
| `GOOGLE_SHEETS_ENABLED` | Sheets 사용 여부 | `true` |
| `GOOGLE_SHEETS_CREDENTIALS_LOCATION` | 서비스 계정 키 경로 | 없음 |
| `GOOGLE_FORMS_ENABLED` | Forms 사용 여부 | `false` |
| `GOOGLE_FORMS_OAUTH_CREDENTIALS_LOCATION`, `GOOGLE_FORMS_TOKEN_DIRECTORY` | OAuth 파일, 토큰 경로 | 없음 |

운영 환경에서는 개발용 기본값을 반드시 새 값으로 바꾸세요.

</details>

<details>
<summary><b>배포 방법 보기</b></summary>

<br>

**백엔드 서버**

- [ ] `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` 설정
- [ ] `ECR_REGISTRY`, `ECR_REPOSITORY`, `ADMIN_INTERNAL_TOKEN` 설정
- [ ] 홈 디렉터리에 `ohgiraffer-sheets-key.json`, `ohgiraffer-forms-oauth-client.json`, `forms-tokens/` 준비
- [ ] `promtail-backend-config.yml`의 `clients.url`을 모니터링 서버 주소로 변경
- [ ] `promtail` 볼륨에 `app-logs:/var/log/campflow:ro` 추가
- [ ] 실제 데이터가 있다면 백업 후 `spring.flyway.locations`에서 `db/seed/be3` 제외

```bash
docker compose -f docker-compose-backend.yml up -d
```

**모니터링 서버**

- [ ] `loki`에서 자기 자신을 가리키는 `depends_on` 삭제
- [ ] `GRAFANA_ADMIN_PASSWORD` 설정 (없으면 `admin` / `admin`)
- [ ] 3000, 3100, 9090 포트 접근 제한
- [ ] `docker/prometheus/prometheus.yml`의 수집 대상 변경

```bash
export GRAFANA_ADMIN_PASSWORD='<강력한 비밀번호>'
docker compose -f docker-compose-monitor.yml up -d
```

</details>

<br>

## 🤝 협업 규칙

| 항목 | 규칙 |
|---|---|
| **브랜치** | `develop` 기준, `feature/{이름}-{기능}`에서 작업 후 PR |
| **커밋** | `[FEATURE]`, `[UPDATE]`, `[BUGFIX]` 같은 태그로 시작 |
| **이슈·PR** | `.github` 템플릿 사용, CodeRabbit 자동 리뷰 |
| **DB 스키마** | `VyyyyMMdd_HHmm__설명.sql` 추가, 적용된 파일은 수정 금지 |

<br>

## 👥 팀원

[@sooyoung0927](https://github.com/sooyoung0927) · [@imnotquaso](https://github.com/imnotquaso) · [@030clin](https://github.com/030clin) · [@JISEOKBEOM](https://github.com/JISEOKBEOM) · [@pjm0202](https://github.com/pjm0202)
