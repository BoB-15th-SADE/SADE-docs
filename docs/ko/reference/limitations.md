# 지원 범위와 제한

## 입력

| 입력 | 지원 | 미지원 |
|---|---|---|
| 코드 가져오기 | GitHub.com, Enterprise Cloud, Enterprise Server 저장소. zip 파일이나 폴더 업로드(500 MB 이하) | GitLab, Bitbucket 직접 연결 |
| 언어와 프레임워크 | Spring Boot(Java, Kotlin), Express, NestJS, Fastify, Next.js, Laravel, Symfony, Slim 4, 프레임워크 없는 PHP, FastAPI. Rust는 reqwest 외부 호출만 | 그 밖의 언어와 프레임워크(Go, Ruby, .NET, FastAPI 밖의 Python 등) |
| 서비스 주소와 게이트웨이 | docker compose, Kubernetes Service, Ingress, Gateway API `HTTPRoute`, Spring Cloud Gateway, Zuul, nginx `location`, Kong 선언 파일 | 렌더링하지 않은 Helm 템플릿 |
| 명세 | OpenAPI 3.0, 3.1 JSON, 2 MiB 이하. 파일 업로드, 허용한 폴더 주소에서 가져오기(한 번에 20개) | YAML, Swagger 2.0, 외부 `$ref`, 로그인이 필요한 명세 주소 |
| 로그 | 파일 업로드: CSV, JSON 액세스 로그(Caddy, Traefik 등), nginx와 Apache 액세스 로그. 한 번에 5개, 파일당 기본 200 MiB. syslog TLS(RFC 5424, 3164), 내부망 평문 syslog. Kafka: JSON과 액세스 로그, TLS, SASL PLAIN, SCRAM | Splunk 같은 SIEM 직접 연동, Kafka Avro, Protobuf, Kerberos, OAUTHBEARER |
| API 종류 | HTTP REST API | GraphQL, gRPC, SOAP |

프레임워크마다 찾는 정도가 다릅니다. API 식별, 요청 파라미터, 응답 필드, 인증 필요 여부, 개인정보 필드, 개인정보 흐름, DB 접근을 어디까지 지원하는지는 [저장소 README의 지원 범위](https://github.com/BoB-15th-SADE/sade-api#지원-범위)에 있습니다.

## 제한

### 접속과 기록

- 대시보드에 사용자 로그인과 권한 구분이 없습니다. 기본은 설치한 서버에서만 열립니다. 다른 PC에서 열면 방화벽으로 접속 주소를 제한합니다.
- 코드 스캔 API와 Source Code 화면만 선택 토큰(`SADE_CODE_SCAN_API_TOKEN`)으로 막을 수 있습니다.
- 누가 무엇을 바꿨는지 남기는 감사 로그가 없습니다.

### 코드와 로그

- 코드 스캔은 매번 커밋 전체를 다시 읽습니다. 바뀐 파일만 읽는 증분 스캔은 없습니다.
- 스캔 한 번에 파일 20000개, 읽은 파일 합계 100 MB, 압축 파일 1 GB까지 읽습니다. 넘는 파일, Git LFS 파일, UTF-8이 아닌 파일은 읽지 않고 결과에 따로 보여 줍니다.
- 수집한 범위만 압니다. 수집 기간에 호출되지 않은 API는 로그로 찾지 못합니다. 로그에 본문이 없으면 로그로 민감정보를 찾지 못합니다.
- syslog, Kafka로 들어온 로그는 저장만 됩니다. 분석은 Log Sources의 로그 분석에서 다시 분석을 눌러야 돕니다.
- 큰 로그 파일은 `SADE_MAX_UPLOAD_BYTES`로 100 GiB까지 받게 할 수 있습니다. 그 크기를 끝까지 저장하고 분석한다는 보장은 아닙니다. 디스크, 메모리, 시간은 [대용량 로그 파일 처리](https://github.com/BoB-15th-SADE/sade-api/blob/main/docs/log-pipeline-performance.md)를 보고 대표 파일로 먼저 재 봅니다.
- 게이트웨이 경로 규칙, context path, 주소별 서비스 이름, 환경별 배포 근거는 설정 API로만 넣을 수 있습니다. 서비스 이름 화면에는 이름 합치기만 있습니다.

### 판정

- 인증은 코드와 명세의 선언만 읽습니다.
    - 요청이 실제로 막히는지 호출해 확인하지 않습니다.
    - 객체 단위 권한 검사(BOLA, IDOR)는 판정하지 않습니다.
    - 근거가 모자라면 "인증 없음"이 아니라 "모름"으로 둡니다.
- 관리 우선순위는 검토 순서입니다. 취약점과 법 위반은 판정하지 않으며, 근거가 없으면 미평가로 둡니다.
- 업무상 중요도(그 API가 회사에 얼마나 중요한지)는 우선순위에 넣지 않습니다.
- P1은 그 분석의 관측 결과입니다. 다음 분석에서 P1이 사라져도 조치가 끝났다는 뜻은 아닙니다.
- Zombie는 서비스 로그가 있어야 판정합니다. 로그가 없는 서비스의 API는 Zombie로 나오지 않습니다.
- 보안 점검 항목 89개 중 SADE가 수집 자료로 판정하는 것은 14개입니다. 나머지는 회사 자료로 확인합니다. 일부 규칙은 필드 이름과 경로 이름으로 고르기 때문에 이름이 특이하면 놓칩니다.
- 점검의 양호는 수집한 자료 안에서 기준을 충족했다는 뜻입니다. 안전하다는 인증이 아닙니다.
- Flows의 영향 범위는 3단계까지 따라갑니다. 테이블에 닿는 API도 3단계까지 거꾸로 찾습니다. 이 관계는 코드와 호출 기록에서 온 근거이고, DB 쿼리 기록으로 확인한 것은 아닙니다.

### SADE AI와 알림

- SADE AI는 연결한 AI 모델을 씁니다. 기본은 무료 Gemini 모델과 내부망 모델 서버만 실행합니다.
- AI의 답과 놓친 민감 필드 제안은 참고 의견입니다. 판정과 관리 우선순위를 바꾸지 않습니다. 필드 제안은 사람이 데이터 유형 규칙에 넣어야 반영됩니다.
- 알림은 Slack DM만 보냅니다. 새로 P1이 된 API만 알리고, 지난 분석을 거슬러 보내지 않습니다.

### 하지 않는 일

- SADE는 트래픽 경로에 장비를 두지 않고, API를 호출해 점검하지 않으며, 요청을 차단하지 않습니다.
- 명세 폴더 주소를 허용한 경우에만 그 주소에서 명세 파일을 받아 옵니다.
