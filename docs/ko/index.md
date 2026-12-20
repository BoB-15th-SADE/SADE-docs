# SADE

SADE는 기업의 소스 코드, API 명세(OpenAPI), 로그를 합쳐 API 목록(Inventory)과 서비스 사이 호출 흐름(Flows)을 만들고, API마다 관리 우선순위(P1~P5)를 매기는 도구입니다. 보안 담당자는 이 결과로 먼저 검토할 API를 고르고, 「기업 API 보안 관리 안내서」 점검 항목에 걸린 API를 담당자에게 넘깁니다.

SADE는 기업 내부망에 Docker 컨테이너로 설치합니다. 이미 있는 자료를 읽어 분석하므로 트래픽 경로에 장비를 두지 않고, API를 호출해 점검하거나 요청을 막지 않습니다.

소스 코드는 GitHub에서 받아 읽거나 zip 파일, 폴더로 올립니다. 분석이 끝나면 받은 코드 파일은 지우고 결과만 남깁니다. 로그 본문의 값은 저장 전에 타입으로 바꾸고, 민감정보는 유형 이름만 남깁니다.

<div class="sade-links" markdown>

[<span class="sade-card-title">보안 검토 자료</span><span>저장하는 것, 네트워크, 인증 정보 보관</span>](getting-started/security-review.md)

[<span class="sade-card-title">설치와 첫 연결</span><span>Docker로 설치하고 첫 자료를 연결합니다</span>](getting-started/quickstart.md)

[<span class="sade-card-title">샘플로 첫 결과 보기</span><span>샘플 CSV 하나로 Inventory와 우선순위를 확인합니다</span>](getting-started/first-run.md)

[<span class="sade-card-title">점검 흐름</span><span>자료 연결부터 담당자 전달까지 7단계</span>](getting-started/workflow.md)

[<span class="sade-card-title">연동 가이드</span><span>소스 코드, OpenAPI 명세, 로그(CSV, 로그 파일, syslog, Kafka)</span>](connect/logs.md)

[<span class="sade-card-title">관리 우선순위</span><span>P1~P5를 정하는 근거와 규칙</span>](features/priority.md)

[<span class="sade-card-title">보안 점검과 SADE AI</span><span>안내서 점검 89개, 조치 요청서, AI 채팅</span>](features/assessments.md)

[<span class="sade-card-title">동작 원리</span><span>API 식별, 로그 처리, 코드 스캔, 민감정보, 노출 판정</span>](how-it-works/index.md)

</div>

## 화면별로 확인하는 것

| 확인할 것 | 화면 |
|---|---|
| 기업에 있는 API, 명세에도 코드에도 없는데 호출되는 API | [Inventory](features/inventory.md)의 Shadow 표시 |
| 명세나 코드에는 있는데 호출이 없는 API | [Inventory](features/inventory.md)의 Zombie 표시 |
| 먼저 검토할 API | [관리 우선순위](features/priority.md)의 P1~P5와 판정 근거 |
| 외부에서 호출되는 API, 민감정보를 주고받는 API | [API 상세](features/api-details.md)의 접근 범위, 인증 근거, 민감정보 유형 |
| 요청이 지나가는 서비스, DB, 외부 목적지 | [Flows](features/flows.md)의 서비스 맵 |
| API 하나를 부르는 쪽과 그 API가 닿는 테이블 | [Flows](features/flows.md#api)의 API별 흐름 |
| 안내서 점검 항목에 걸린 API와 조치 요청서 | [Assessment](features/assessments.md) |
| API를 고칠 담당 후보 | [API 상세](features/api-details.md#owner) 요약의 담당자 (CODEOWNERS, 마지막 수정자) |

## 입력

| 입력 | 받는 방법 | 알 수 있는 것 |
|---|---|---|
| 소스 코드 | GitHub 저장소 스캔(GitHub.com, Enterprise Cloud, Enterprise Server), zip 파일이나 폴더 올리기 | 코드에 선언된 API와 위치, 인증 근거, 서비스 사이 호출, DB 접근, 게이트웨이 경로 규칙 |
| 명세 | OpenAPI 3.0, 3.1 JSON 업로드, 허용한 내부 주소에서 가져오기 | 문서로 관리하는 API와 필드 |
| 로그 | 로그 파일 업로드(CSV, JSON 줄, nginx, Apache), syslog(TLS) 수신, Kafka 구독 | 실제 호출된 API, 호출 수, 호출한 주소, 서비스 사이 흐름 |

입력 하나만 있어도 결과가 나옵니다. API마다 확인한 입력을 `Code`, `Spec`, `Log`로 표시합니다.

## 현재 지원 범위 {#support}

| 구분 | 지원 | 아직 지원하지 않음 |
|---|---|---|
| 코드 분석 | Spring Boot(Java, Kotlin), Express, NestJS, Fastify, Next.js, Laravel, Symfony, Slim 4. 일부 지원: 프레임워크 없는 PHP, FastAPI, Rust의 reqwest 외부 호출 | Go, Flask, Django, Koa, hapi 등 위에 없는 언어와 프레임워크 |
| DB 접근 | JPA, JDBC(JdbcTemplate, JdbcClient, Spring Data JDBC), MyBatis, QueryDSL, jOOQ, R2DBC, MongoTemplate, Prisma, Mongoose 등 | |
| 코드 저장소 | GitHub.com, GitHub Enterprise Cloud, Enterprise Server. GitHub에 없는 코드는 zip 파일이나 폴더로 올립니다 | GitLab, Bitbucket 직접 연결 |
| 명세 | OpenAPI 3.0, 3.1 JSON | YAML 파일, Swagger 2.0, 외부 `$ref`로 나뉜 파일 |
| 로그 | CSV, JSON 액세스 로그(Caddy, Traefik 등), nginx, Apache 액세스 로그, syslog, Kafka | SIEM 직접 연동 |
| API 종류 | HTTP REST API | GraphQL, gRPC, SOAP |
| 배포 설정 | docker compose | Kubernetes, Helm |

- 프레임워크마다 지원 정도가 다릅니다. 항목별 표는 [저장소 README의 지원 범위](https://github.com/BoB-15th-SADE/sade-api#지원-범위)에 있습니다.
- 코드를 읽지 못하는 서비스도 OpenAPI 명세와 로그를 넣으면 API 목록, 호출 흐름, 관리 우선순위를 볼 수 있습니다. 코드에서만 알 수 있는 인증 근거, 핸들러 위치, 담당자 후보는 비어 있습니다.
- 자세한 한도는 [지원 범위와 제한](reference/limitations.md)에 있습니다.

## 결과를 읽을 때

결과는 연결한 자료 안에서 확인한 사실입니다. 근거가 모자란 항목은 "미확인"이나 "미평가"로 남기고 안전으로 표시하지 않습니다. 미평가가 많은 API는 자료를 더 연결한 뒤 다시 봅니다.

취약점이나 법 위반 여부는 판정하지 않습니다. 판정하지 않는 범위는 [지원 범위와 제한](reference/limitations.md)에 있습니다.
