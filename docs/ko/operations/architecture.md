# 구성과 데이터 처리

## 컨테이너

`./sade.sh`(Windows는 `.\sade.cmd`)나 `docker compose up` 한 번에 아래 컨테이너가 뜹니다.

호스트에 포트를 여는 컨테이너는 frontend와 vector뿐입니다. 나머지는 내부 네트워크에서만 닿습니다.

- frontend: 대시보드 8443. 기본은 설치한 서버(`127.0.0.1`)에만 엽니다.
- vector: TLS syslog 6514. 평문 syslog 1514는 대시보드에서 켰을 때만 듣고, 기본은 설치한 서버에만 엽니다.

| 서비스 | 하는 일 |
|---|---|
| frontend | Nginx. 8443(컨테이너 안에서는 443)으로 대시보드를 내주고 `/api/` 요청을 backend로 넘깁니다 |
| backend | FastAPI. 화면 API, 연결 설정, 명세 등록, 코드 업로드 받기, 로그 파일 업로드와 민감정보 탐지, 결과 조회, SADE AI 채팅을 맡습니다. 알림 발송도 backend 안의 별도 스레드가 합니다. 코드 스캔과 매핑은 하지 않습니다 |
| code-worker | GitHub 저장소나 업로드한 zip, 폴더의 코드를 읽어 API, 요청과 응답 필드, 인증 선언, 서비스 호출, DB 접근, 게이트웨이 설정을 찾고 민감정보 유형을 판정합니다 |
| analysis-worker | ClickHouse 로그를 API별로 집계합니다. 매퍼가 코드, 명세, 로그를 합쳐 Inventory, Shadow와 Zombie 상태, Flows, 관리 우선순위를 만듭니다 |
| postgres | 입력(staging), 결과(result), 운영 설정(ops)을 저장합니다 |
| clickhouse | 값을 가린 로그를 저장하고 집계합니다 |
| vector | 로그 파일, syslog, Kafka 로그를 받아 필드를 맞추고 값을 가린 뒤 ClickHouse에 씁니다 |
| migrate, syslog-certs | 시작할 때 한 번 돌고 끝납니다. DB 마이그레이션 적용, syslog 인증서 생성 |

```text
GitHub, zip, 폴더 ──▶ code-worker ───────────────┐
OpenAPI 명세 ───────▶ backend ───────────────────┤
로그 파일 ──────────▶ backend ─▶ vector ─┐       ▼
syslog, Kafka ────────────────▶ vector ─┤   PostgreSQL ◀──▶ analysis-worker
                                         ▼       │           (집계, 매퍼, 우선순위)
                                    ClickHouse ──┼──────────▶ analysis-worker
                                                 ▼
                                    backend ─▶ frontend (대시보드)
```

- 컨테이너끼리는 PostgreSQL 표로 자료를 주고받습니다.
- 코드 스캔, 명세 등록, 로그 분석, 설정 저장이 끝나면 매핑이 자동으로 다시 돕니다. 결과는 모두 만들어진 뒤 한 번에 바뀝니다.
- 화면은 마지막으로 끝난 분석 결과만 읽습니다.
- 로그가 많으면 Vector를 두 대로 나눠 돌릴 수 있습니다(`compose.log-scale.yaml`). 기본은 한 대입니다.

## 접속과 인증 {#access}

- 대시보드에는 사용자 로그인과 권한 구분이 없습니다. 접속할 수 있는 사람은 모든 화면을 보고 설정을 바꿀 수 있습니다.
- 그래서 기본 설정은 설치한 서버에서만 열립니다. 다른 PC에서 열려면 `SADE_HTTPS_BIND`를 바꾸고 방화벽으로 접속 주소를 제한합니다.
- `SADE_CODE_SCAN_API_TOKEN`을 넣으면 Source Code 화면과 코드 스캔 API에 이 토큰이 필요합니다. CI는 Bearer 토큰으로 보내고, 대시보드는 토큰을 한 번 넣으면 1시간 동안 열립니다. 비워 두면 토큰 없이 씁니다.
- 누가 무엇을 바꿨는지 남기는 감사 로그는 없습니다.

## 데이터 처리

| 구분 | 내용 |
|---|---|
| 남기는 것 | 시각, 서비스, 서버, 메서드, 요청 경로, 쿼리 파라미터 이름, 응답 코드, trace ID, 출발지 IP, 필드 이름과 타입, 민감 유형 이름 |
| 남기지 않는 것 | 요청과 응답 본문의 값, 쿼리 파라미터 값, 민감정보 값 |
| 본문 | 저장 전에 값을 타입으로 바꿉니다. 예: `{"phone":"010-1234-5678"}` → `{"phone":"<string>"}` |
| 경로 | 쿼리와 `;` 뒤 값은 지우고 저장합니다. 경로 안에 든 값(예: `/orders/123`의 `123`)은 그대로 남습니다 |
| 코드 | GitHub.com 저장소는 커밋 압축 파일 하나를 임시 파일로 받아 읽고 지웁니다. GitHub Enterprise는 API로 파일을 하나씩 읽습니다. 업로드한 코드는 스캔이 끝나면 지웁니다. 분석 결과(API, 코드 위치, 호출)만 저장합니다 |
| 업로드 중인 로그 파일 | 암호화한 임시 파일에 두었다가 Vector로 보낸 뒤 지웁니다 |
| 연결 정보 | GitHub 토큰, AI 모델 제공자 키, 알림 Bot Token은 `SADE_SECRET_KEY`로 암호화해 DB에 둡니다. Kafka 인증 정보는 `kafka-secrets` 볼륨에 두고 DB에는 넣지 않습니다. 모두 화면과 API 응답에 내보내지 않습니다 |
| 점검 증적 | 증적 검토를 켰을 때 올린 PDF, 인용 문장, 검토 의견도 `SADE_SECRET_KEY`로 암호화해 둡니다 |
| 외부 전송 | 밖으로 나가는 연결은 이용자가 직접 연결한 GitHub, Kafka, 허용한 명세 주소, AI 모델 제공자, 알림을 켰을 때의 Slack입니다. 분석 자료는 [SADE AI](../features/assessments.md#data) 기능을 쓸 때만 AI 모델 제공자로 보냅니다 |

`SADE_SECRET_KEY`는 바꾸지 않습니다. 키를 바꾸면 이미 저장한 토큰과 증적을 읽을 수 없습니다. `./sade.sh`는 키가 비어 있을 때만 새로 만듭니다.

## 보관 기간

| 자료 | 기본 | 설정 |
|---|---|---|
| 값을 가린 로그 줄 | 30일 | `SADE_LOG_RETENTION_DAYS` |
| API별 날짜별 호출 수 | 400일 | `SADE_LOG_DAILY_RETENTION_DAYS` |
| API 최초 발견, 마지막 호출 시각 | 로그 줄이 지워진 뒤에도 유지 | |

## 설정 {#settings}

`.env`에서 바꾸고 `./sade.sh`(Windows는 `.\sade.cmd`)나 `docker compose up -d`로 다시 시작합니다. 전체 목록과 설명은 저장소의 `.env.example`에 있습니다.

### 접속과 키

| 이름 | 기본 | 뜻 |
|---|---|---|
| `SADE_HTTPS_BIND`, `SADE_HTTPS_PORT` | `127.0.0.1`, `8443` | 대시보드 주소와 포트. 다른 PC에서 열려면 `0.0.0.0` 등으로 바꿉니다. 포트를 `443`으로 바꾸면 주소에 포트 없이 접속합니다 |
| `SADE_SECRET_KEY` | 없음 | 연결 정보를 암호화하는 키. 비어 있으면 시작하지 않습니다. `./sade.sh`가 처음에 채웁니다 |
| `SADE_CODE_SCAN_API_TOKEN` | 없음 | 코드 스캔 API와 Source Code 화면에 요구할 토큰. 32자 이상 무작위 값 |
| `SADE_AI_FREE_ONLY` | `1` | 무료 Gemini 모델과 내부망 모델 서버만 실행합니다. `0`이면 다른 모델도 씁니다 |
| `SADE_AI_GEMINI_KEY` | 없음 | 서버에 둘 Gemini 키. 화면의 AI 설정에 저장해도 됩니다 |
| `SADE_EVIDENCE_REVIEWERS` | 없음 | 점검 증적 검토자와 각자의 토큰(JSON). 비우면 증적 업로드와 검토가 꺼집니다 |

### 로그

| 이름 | 기본 | 뜻 |
|---|---|---|
| `SADE_SYSLOG_HOST` | `localhost` | 다른 서버가 syslog를 보낼 이 서버의 이름이나 IP. 인증서 이름이 됩니다 |
| `SADE_SYSLOG_PORT` | `6514` | TLS syslog 포트 |
| `SADE_SYSLOG_PLAIN_BIND`, `SADE_SYSLOG_PLAIN_PORT` | `127.0.0.1`, `1514` | 평문 syslog 주소와 포트. 대시보드에서 켰을 때만 받습니다 |
| `SADE_LOG_RETENTION_DAYS` | 30 | 가린 로그 보관 일수 |
| `SADE_LOG_DAILY_RETENTION_DAYS` | 400 | 날짜별 호출 수 보관 일수 |
| `SADE_LOG_TIMEZONE` | `Asia/Seoul` | 시간대가 없는 로그 시각을 읽을 시간대. 소스에 따로 정하면 그 값이 먼저입니다 |
| `SADE_EXTRA_HOSTS` | 없음 | DNS에 없는 이름을 `이름=IP`로, 쉼표로 이어 적습니다 (예: Kafka 브로커) |
| `SADE_MAX_UPLOAD_BYTES` | 200 MiB | 로그 파일 하나의 업로드 한도. 최대 100 GiB까지 올릴 수 있습니다 |
| `SADE_LOG_INCREMENTAL` | `0` | `1`이면 단순한 수신 로그는 이전 집계를 다시 씁니다 |
| `SADE_LOG_ANALYSIS_TIMEOUT` | 600 | 로그 분석에서 ClickHouse 쿼리 하나를 기다리는 초 |

### 매핑

| 이름 | 기본 | 뜻 |
|---|---|---|
| `SADE_LOG_ID_MIN_VALUES` | 20 | 경로의 같은 자리에 값 종류가 이보다 많으면 ID(`{id}`)로 봅니다 |
| `SADE_PATH_CASE_INSENSITIVE_SERVICES` | 없음 | 경로 대소문자를 구분하지 않을 서비스. 쉼표로 잇고 `*`는 모든 서비스 |
| `SADE_PATH_LAST_PARAM_MATCHES_REST` | `false` | `true`면 마지막 자리의 경로 변수가 더 긴 로그 경로도 받습니다 (예: `/files/{name}`과 `/files/a/b`) |

### 코드와 명세

| 이름 | 기본 | 뜻 |
|---|---|---|
| `SADE_SCAN_ARCHIVE` | `1` | GitHub.com 저장소를 압축 파일 하나로 받습니다. `0`이면 API로 파일을 하나씩 읽습니다 |
| `SADE_SCAN_MAX_FILES` | 20000 | 스캔 한 번에 읽는 파일 수 한도 |
| `SADE_SCAN_MAX_BYTES` | 100000000 (100 MB) | 읽은 파일 크기 합계의 한도 |
| `SADE_SCAN_MAX_ARCHIVE_BYTES` | 1000000000 (1 GB) | 받는 압축 파일 크기의 한도 |
| `SADE_SPEC_FETCH_ALLOWED_DIRECTORIES` | 없음 | 명세를 가져올 내부망 폴더 주소 목록. 주소는 `/`로 끝납니다 |
| `SADE_SPEC_FETCH_ALLOWED_PUBLIC_DIRECTORIES` | 없음 | 명세를 가져올 공개 폴더 주소 목록. HTTPS만 됩니다 |

한도를 넘은 파일은 읽지 않고, Source Code 스캔 결과의 "읽지 못한 파일"에 나옵니다.

## 업데이트

```bash
git pull
./sade.sh          # 또는 docker compose up -d --build
```

- PostgreSQL 마이그레이션은 `migrate`가 시작할 때 적용합니다.
- 로그용 표와 열은 backend가 시작할 때 없으면 만듭니다.
- ClickHouse 초기화 파일은 데이터 볼륨이 빈 첫 실행에만 돕니다.
- `.env`는 지우지 않습니다. 저장한 토큰은 그 안의 `SADE_SECRET_KEY`로만 읽습니다.
