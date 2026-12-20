# 코드 스캔

code-worker가 저장소의 커밋 하나, 또는 업로드한 zip이나 폴더를 읽어 API, 필드, 인증 판정, 서비스 사이 호출, DB 접근, 게이트웨이 경로, 개인정보 흐름을 찾습니다. 코드를 실행하거나 빌드하지 않고 소스와 설정 파일만 읽습니다.

언어마다 읽는 방법은 다르지만, 읽은 결과는 하나의 공통 형식으로 바꾼 뒤 같은 규칙으로 호출과 흐름을 잇습니다.

<div class="sade-pipe" markdown>
<div markdown><span class="sade-pipe-title">코드 받기</span>GitHub 커밋, zip, 폴더</div>
<div markdown><span class="sade-pipe-title">파일 고르기</span>언어별 소스, 설정</div>
<div markdown><span class="sade-pipe-title">설정 해석</span>프레임워크 설정, compose</div>
<div class="is-key" markdown><span class="sade-pipe-title">코드 분석</span>API, 인증, 호출, DB, 흐름</div>
<div markdown><span class="sade-pipe-title">결과</span>Inventory, Flow, OpenAPI</div>
</div>

## 1. 코드 받기와 읽기 한도

| 받는 방법 | 처리 |
|---|---|
| GitHub.com 저장소 | 브랜치의 최신 커밋을 고정하고, 그 커밋의 압축본 하나를 받아 읽습니다. 압축본이 한도보다 크거나 쓸 수 없으면 API로 파일을 하나씩 읽습니다 |
| GitHub Enterprise | API로 파일을 하나씩 읽습니다 |
| zip, 폴더 업로드 | 같은 파일 고르기와 한도를 씁니다. 커밋이 없어 커밋 이력도 읽지 않습니다. 업로드 크기 한도는 기본 500MB(`SADE_CODE_UPLOAD_MAX_BYTES`) |

`.env`의 `SADE_SCAN_ARCHIVE=0`으로 GitHub.com도 파일을 하나씩 읽게 할 수 있습니다.

| 한도 | 기본값 | 설정 |
|---|---|---|
| 읽는 파일 수 | 20,000개 | `SADE_SCAN_MAX_FILES` |
| 읽는 파일 크기 합계 | 100MB | `SADE_SCAN_MAX_BYTES` |
| GitHub 압축본 크기 | 1GB. 넘으면 파일을 하나씩 읽음 | `SADE_SCAN_MAX_ARCHIVE_BYTES` |

- 한도에 닿으면 덜 필요한 파일부터 뺍니다. 빌드 파일과 `application*` 설정을 먼저, 그다음 `.java`, `.kt`, 그다음 나머지를 읽습니다.
- 언어마다 빌드 결과, 의존성, 테스트 폴더는 읽지 않습니다. 예: `target`, `build`, `.gradle`, `src/test`, `node_modules`, `dist`, `.next`, `*.spec.*`, `*.test.*`, `vendor`, `tests`, `venv`, `migrations`
- Python과 Rust는 `.env`의 `SADE_LANG_PYTHON=0`, `SADE_LANG_RUST=0`으로 끌 수 있습니다. 끄면 그 언어 파일을 읽지 않습니다.

### 읽지 못한 파일

조용히 빼지 않고 스캔 이슈로 남깁니다. 스캔 상세에 읽으려던 파일 수, 읽은 파일 수, 읽지 못한 파일 예시(최대 20개)가 나옵니다.

| 이슈 | 원인 |
|---|---|
| `SOURCE_LIMIT` | 파일 수나 크기 한도에 닿음 |
| `GIT_LFS_POINTER` | Git LFS 포인터 파일 |
| `SOURCE_ENCODING` | UTF-8이 아님 |
| `UNREADABLE_SOURCE` | 심볼릭 링크, 안전하지 않은 zip 항목 |
| `SUBMODULE_UNREADABLE` | Git 서브모듈 |
| `GITHUB_TREE_TRUNCATED`, `GITHUB_TREE_LIMIT` | GitHub가 파일 목록을 잘랐거나 목록 요청 한도에 닿음 |

DB 주소는 종류, 호스트, 포트, DB 이름만 남깁니다. FastAPI와 Rust 코드에서 읽은 주소는 사용자 이름, 비밀번호, 쿼리 값, 토큰처럼 보이는 글자를 지우고 남깁니다.

## 2. 지원 범위

| 언어 | 프레임워크 | 읽는 것 |
|---|---|---|
| Java, Kotlin | Spring Boot | `@RestController`, `@Controller`와 매핑 어노테이션, WebFlux와 WebMvc.fn의 `RouterFunctions`, Kotlin 라우터 DSL, 라이브러리가 여는 API(actuator, spring-data-rest, springdoc 등), OpenAPI로 생성한 Controller |
| JavaScript, TypeScript | Express, NestJS, Fastify | 라우트 등록, 데코레이터, 미들웨어. `routing-controllers`는 Express로 읽음 |
| JavaScript, TypeScript | Next.js | `pages/api`, `app/**/route.ts` |
| JavaScript, TypeScript | 프레임워크 없음 | `http.createServer`. 읽을 수 있는 만큼만 |
| PHP | Laravel, Symfony, Slim 4 | 라우트 파일, `#[Route]`, Symfony YAML 라우트, 미들웨어 |
| PHP | 프레임워크 없음 | 웹 서버 문서 루트 아래 PHP 파일을 URL로 봄 |
| Python | FastAPI | 데코레이터, `include_router`, `add_api_route`, Starlette `Mount`. WebSocket은 목록에 넣지 않음 |
| Rust | | reqwest로 보내는 외부 호출만. 라우트는 읽지 않음 |

- 프레임워크별로 어디까지 되는지는 저장소 README의 지원 범위 표에 있습니다. ◐는 일부만 읽는다는 뜻입니다.
- Koa, hapi, Hono, GraphQL, NestJS microservices처럼 읽지 않는 프레임워크를 찾으면 `FRAMEWORK_UNSUPPORTED` 이슈로 남깁니다. "API 없음"으로 보이지 않게 하려는 것입니다.

## 3. 서비스 이름

모든 언어가 같은 규칙을 씁니다. 아래 순서로 처음 있는 이름을 씁니다.

| 순서 | 출처 |
|---|---|
| 1 | `OTEL_SERVICE_NAME` |
| 2 | compose 서비스 키 |
| 3 | 코드에 적힌 이름. Spring `spring.application.name`(또는 compose의 `SPRING_APPLICATION_NAME`), `nest-cli.json` 프로젝트나 `package.json` 이름, `composer.json` 이름 |
| 4 | 폴더 이름 |

- 나머지 이름(`container_name`, `hostname` 포함)은 다른 이름으로 남깁니다. 로그나 다른 서비스가 그 이름을 쓰면 매핑에서 같은 서비스로 합칩니다.
- Spring의 `spring.application.name`은 프로필에 따라 갈리지 않고 값이 하나일 때만 씁니다.
- Spring 프로필은 스캔 옵션에서 정한 프로필, compose의 `SPRING_PROFILES_ACTIVE`, 기본 설정의 `spring.profiles.active` 순서로 정합니다. 프로필에 따라 경로가 달라지면 기본값을 쓰고 `MAPPING_PROFILE_DEPENDENT` 이슈를 남깁니다.

## 4. API와 필드

| 읽는 것 | 결과 |
|---|---|
| 라우트 선언(어노테이션, 데코레이터, 등록 호출, 라우트 파일) | 메서드와 경로. 여러 메서드, 경로 조합은 각각 API로 만듭니다 |
| 경로, 쿼리, 헤더, 쿠키, 본문 파라미터와 반환 타입 | 요청, 응답 필드와 타입 |
| DTO, record, data class, TypeScript 타입, zod 스키마, Pydantic 모델 | 필드 구조, 직렬화 이름(Jackson 이름 설정, alias 등), 필수 여부 |

- 경로 상수는 문자열과 단순 연결까지 계산합니다. 더 복잡한 식은 해석하지 못한 것으로 남깁니다.
- 외부 라이브러리 타입처럼 소스가 없는 타입은 `unresolved`로 남기고 필드 비교에서 뺍니다.
- Spring 핸들러나 Controller에 `@Deprecated`, `@Operation(deprecated = true)`가 있으면 폐기 예정으로 표시합니다.

### 실행되는 애플리케이션 안의 Controller만

저장소에 Controller가 있어도 실행되는 애플리케이션이 그 Controller를 읽지 않으면 API가 아닙니다. Spring은 `@SpringBootApplication`의 component scan 범위를 계산해 Controller가 그 안에 있는지 봅니다.

| 이슈 | 뜻 | 결과 |
|---|---|---|
| `APPLICATION_SCAN_UNRESOLVED` | 그 애플리케이션의 스캔 범위를 계산하지 못함 | Spring: 그 애플리케이션의 API로 넣지 않음. NestJS: 목록에 넣고 불확실로 표시 |
| `CONTROLLER_NOT_IN_APPLICATION` | 모든 애플리케이션이 그 Controller를 범위 밖으로 둠 | 목록에 넣지 않음 |

- 범위 밖이어도 auto-configuration, `@Import`, `@EnableX`로 켜지는 Controller는 넣습니다.
- 애플리케이션 클래스가 하나도 없으면 모든 Controller를 넣습니다.
- Laravel은 라우트 파일을 불러오는 곳을 읽지 못하면 같은 이슈를 남기고 그 라우트를 넣지 않습니다.

## 5. 인증 판정

코드에서 API마다 인증이 필요한지 판정합니다. 값은 필요(required), 선택(optional), 없음(anonymous), 모름(unknown) 넷입니다.

| 프레임워크 | 읽는 것 |
|---|---|
| Spring Boot | `SecurityFilterChain`, `SecurityWebFilterChain`, `WebSecurityConfigurerAdapter`의 URL 규칙(Spring처럼 위에서부터 처음 맞는 규칙), `web.ignoring()`. 메서드 보안 `@PreAuthorize`, `@PostAuthorize`, `@Secured`, `@RolesAllowed`, `@PermitAll`, `@DenyAll`. Sa-Token |
| Express | 순서대로 걸린 미들웨어와 가드, passport |
| Fastify | 핸들러와 `onRequest`, `preValidation`, `preHandler` 훅의 인증 검사 |
| Next.js | next-auth, Clerk, iron-session, JWT 검증 호출과 거부 분기 |
| NestJS | `@UseGuards` 같은 가드 선언. 가드 안은 따라가지 않음. 공개 표시(`@Public` 등)를 가드가 읽어 통과시키는 경우와 OAuth 로그인 경로만 "없음" |
| FastAPI | `Depends()`, `Security()`, 미들웨어, 401, 403 예외 |
| PHP | Laravel 미들웨어, Symfony `#[IsGranted]`, Slim 미들웨어, 프레임워크 없는 PHP의 인증 검사 |

- Spring의 `permitAll`은 없음, `authenticated`, `hasRole` 등은 필요입니다.
- 근거가 모자라면 "없음"이 아니라 "모름"입니다. 읽지 못한 규칙이 그 API를 맡을 수 있거나, 규칙이 API와 일부만 겹치거나, 실행 시점 값에 따라 규칙이 바뀌거나, 어떤 규칙에도 맞지 않으면 정하지 않습니다.
- 선언 이름, 인자, 파일과 줄을 근거로 남깁니다.
- 이 판정은 코드에 적힌 근거입니다. 운영에서 실제로 막히는지는 확인하지 않습니다.
- 매핑은 필요를 "선언됨", 없음을 "선언 없음"으로 씁니다. [API 식별](api-identity.md)의 인증 선언 요약을 봅니다.

## 6. 서비스 사이 호출

API 핸들러에서 시작해 호출하는 메서드를 따라가며 HTTP 호출을 찾습니다.

| 언어 | 클라이언트 |
|---|---|
| Java, Kotlin | RestTemplate, RestClient, WebClient, OpenFeign, JDK `HttpClient`, `HttpServiceProxyFactory` |
| JavaScript, TypeScript | fetch, axios, node-fetch, got, undici, superagent, Nest `HttpService` 등. 주소가 정해진 SDK(결제, AI API 등) |
| PHP | Laravel `Http`, Guzzle, Symfony HttpClient, `curl_init`, `file_get_contents` |
| Python | httpx, requests, aiohttp |
| Rust | reqwest |

### 호출 대상의 확정 수준

| 표시 | 뜻 |
|---|---|
| Resolved | 코드와 설정으로 목적지 서비스를 확인함 |
| Candidate | 후보가 하나 있지만 연결 근거가 모자람. 예: OpenFeign 이름, 설정 키만 있는 주소 |
| Unresolved | 목적지를 모르거나 후보가 여럿. 환경 변수, 설정 서버로 정해지는 주소 |

- 주소는 프레임워크 설정, compose 서비스 이름과 네트워크 별칭에 대조합니다.
- `${DB_URL}` 같은 식은 선언일 뿐 실제 호스트로 보지 않습니다. 기본값(`${KEY:default}`)은 후보로만 둡니다.
- 대상 서비스 코드가 같은 스캔에 없으면 내부 연결을 만들지 않고 외부 목적지로 둡니다.
- 대상을 정하지 못하면 `HTTP_CLIENT_UNRESOLVED`, 대상 서비스는 찾았지만 맞는 API가 없으면 `TARGET_API_UNRESOLVED`, 맞는 서비스가 여럿이면 `SERVICE_TARGET_AMBIGUOUS` 이슈를 남깁니다.

## 7. 게이트웨이 경로

| 게이트웨이 | 읽는 설정 |
|---|---|
| Spring Cloud Gateway | `application*.yml`, `*.properties`의 라우트와 `RouteLocatorBuilder` 코드. `Path=` 조건, `StripPrefix`, `SetPath`, `RewritePath` 필터 |
| Zuul | `zuul.routes.*`, `zuul.prefix` |
| nginx | `*.conf`의 `location`, `proxy_pass`, `rewrite` |
| Kong | 선언 파일(`kong.yml`) |
| Kubernetes | Ingress(`pathType`, nginx `rewrite-target`), Gateway API `HTTPRoute` |
| Next.js | 고정 값으로 적힌 `rewrites` |
| Express | http-proxy-middleware, express-http-proxy |

- 라우트마다 경로 조건, 메서드, 바꾸기 규칙, 호스트, 포트, TLS, 환경(Spring 프로필이나 경로의 dev, prod 같은 단어)을 남깁니다.
- 저장소 루트의 `sade-routing.yml`로 검색이 못 찾는 게이트웨이 파일, 그 역할(밖에서 닿는 입구인지, 내부인지), 공개 호스트를 알려 줄 수 있습니다.
- 정확히 옮길 수 없는 규칙(정규식 경로, 변수로 만든 대상, 모르는 바꾸기)은 이유와 함께 건너뛴 규칙으로 남기고 추측하지 않습니다. Spring Cloud Gateway, Zuul의 경로 조건을 읽지 못하면 `GATEWAY_MATCH_UNRESOLVED` 이슈를 남깁니다.
- 해석한 라우트는 바깥 경로를 서비스 API에 연결하는 근거가 됩니다([API 식별](api-identity.md)의 5단계). 밖에서 닿는지 판정할 때도 씁니다([노출 판정](exposure.md)).
- 라우트는 설정 선언입니다. 요청이 실제로 그 길을 지났다는 증거는 아닙니다.

## 8. DB 접근

| 언어 | 읽는 것 |
|---|---|
| Java, Kotlin | JPA Repository와 EntityManager, Hibernate Session, `@Query`(JPQL, native SQL), MyBatis 매퍼와 SqlSession, JdbcTemplate, NamedParameterJdbcTemplate, JdbcClient, Spring Data JDBC, MongoTemplate과 Mongo Repository, QueryDSL, jOOQ, R2DBC |
| JavaScript, TypeScript | Prisma, TypeORM, Sequelize, Mongoose, Knex, Kysely, drizzle, pg, mysql2, mongodb, redis, ioredis |
| PHP | `DB` 파사드, Eloquent, Doctrine, mysqli, PDO |
| Python | asyncpg, psycopg, SQLAlchemy, SQLModel, redis |

DB 접근마다 아래를 남깁니다.

- DB 종류, 실행한 호출, 작업 종류(읽기, 쓰기, 둘 다)
- 테이블. 확정한 테이블이 없으면 빈 목록, 해석하지 못하면 "모름"
- 문장별 명령과, 값을 매개변수로 바꾼 쿼리

테이블 이름은 아래 근거로만 정합니다.

- `@Table`, `@Entity`에 적힌 이름, SQL에 적힌 테이블
- 이름이 없는 JPA 엔티티는 명명 전략이 Spring Boot 기본(`CamelCaseToUnderscoresNamingStrategy`)이거나 설정에 적혀 있을 때만, 그 전략대로 클래스 이름을 바꿉니다(`OrderItem` → `order_item`). 다른 전략이면 "모름"입니다.
- `findByEmail` 같은 메서드 이름에서는 작업 종류(읽기, 쓰기)만 정합니다. SQL을 만들어 내지 않습니다.

설정의 datasource 주소는 DB 노드가 됩니다. 정적으로 읽을 수 없는 Node.js DB 설정은 `DATABASE_UNRESOLVED` 이슈로 남깁니다.

## 9. 개인정보 흐름

요청으로 들어온 개인정보 값이 어디로 가는지 코드 안에서 따라갑니다.

| 구분 | 내용 |
|---|---|
| 출발점 | 요청 값 가운데 이름이나 요청 타입의 필드가 [민감정보 규칙](sensitive-data.md)에 맞는 것. `getParameter("email")`처럼 키로 읽은 값, Map 본문도 포함 |
| 따라가는 길 | 지역 변수, 요청 객체 필드, record, 메서드 호출, 반환 값, 컬렉션 |
| 도착점 | 로그 출력, API 응답, DB 쓰기, 밖으로 보내는 HTTP 호출 |

- DB 도착점은 테이블을 남깁니다. Spring JdbcTemplate SQL에서 값이 들어간 `?` 자리를 확정하면 컬럼까지 남깁니다(INSERT 컬럼 목록, UPDATE SET). WHERE의 `?`는 컬럼으로 보지 않습니다.
- `findByEmail(email)`처럼 값으로 읽기만 하는 DB 호출은 도착점으로 세지 않습니다.
- RestTemplate 호출은 주소 모양과 관계없이 HTTP 도착점으로 셉니다.
- 따라가지 못한 곳(서블릿 필터, 인터셉터, AOP 등 모든 핸들러 앞뒤에서 도는 코드 포함)은 목록으로 남기고 결과를 "일부"로 둡니다. 결과 상태는 완료, 일부, 분석 안 함 셋입니다.
- 한 API에 최대 32개, 한 스캔에 최대 2,000개까지 남깁니다.
- 정적 분석 결과이며 실행 중 실제 전송을 증명하지 않습니다.

## 10. 결과와 상태

스캔 한 번이 아래를 만듭니다.

| 결과 | 내용 |
|---|---|
| 코드 인벤토리 | API, 필드, 핸들러 위치, 인증 판정, 개인정보 흐름 |
| 코드 흐름 | 서비스, DB, 외부 HTTP 목적지 노드와 호출, 라우트, DB 접근 선. 선마다 파일과 줄 근거 |
| 서비스별 OpenAPI 3.1 | Specifications의 코드에서 만든 명세 탭. `info.title`은 서비스 이름. 형식이 맞지 않으면 빼고 `OPENAPI_INVALID` 이슈를 남김 |

| 상태 | 뜻 | 이어지는 일 |
|---|---|---|
| 완료 | 이슈 없이 끝남 | 민감 판정 → 매핑 |
| 부분 완료 | 이슈가 하나 이상 있음. 빠진 위치를 이슈로 남김 | 민감 판정 → 매핑 |
| 실패 | 커밋이나 필요한 파일을 얻지 못함(`SCAN_FAILED`) | 다음 작업을 만들지 않음. 매핑은 이전 결과를 씀 |

??? info "담당자 후보의 근거"

    - `.github/CODEOWNERS`, 루트 `CODEOWNERS`, `docs/CODEOWNERS` 규칙 중 핸들러 파일에 맞는 마지막 규칙의 담당자를 후보로 정합니다. API 상세 요약의 담당자에 나옵니다.
    - GitHub 저장소는 핸들러 코드가 처음 들어온 커밋과 최근 바뀐 커밋도 이력에서 찾아 저장합니다. 업로드한 코드는 이력이 없어 찾지 않습니다.
    - 커밋 작성자는 담당자와 다를 수 있습니다. 이용자가 담당자 변경으로 바꾼 값은 다음 스캔에서도 유지됩니다.
