# 로그 처리와 값 가리기

로그는 Vector를 지나 ClickHouse에 저장되고, analysis-worker가 API별로 집계합니다.

요청과 응답 본문의 값은 저장하기 전에 타입으로 바뀝니다. SADE에 남는 것은 필드 이름, 타입, 민감 유형 이름입니다.

<div class="sade-pipe" markdown>
<div markdown><span class="sade-pipe-title">받기</span>CSV, 로그 파일, syslog, Kafka</div>
<div markdown><span class="sade-pipe-title">필드 매핑</span>기업 필드 → ECS</div>
<div markdown><span class="sade-pipe-title">정리</span>시각, 메서드, 경로</div>
<div class="is-key" markdown><span class="sade-pipe-title">찾기와 가리기</span>민감 유형, 값 → 타입</div>
<div markdown><span class="sade-pipe-title">저장</span>ClickHouse</div>
<div markdown><span class="sade-pipe-title">집계</span>API별 호출, 흐름</div>
</div>

## 받는 방법

| 방법 | 내용 |
|---|---|
| 로그 파일 업로드 (CSV, 로그 파일) | backend가 파일을 읽어 줄마다 Vector로 보냄 |
| 로그 파일 업로드 | 한 줄에 하나인 로그. JSON 액세스 로그(Caddy, Traefik 등), nginx, Apache 액세스 로그 |
| syslog | TLS(기본 6514). TLS를 못 쓰는 장비를 위한 평문 syslog는 화면에서 켜야 열림 |
| Kafka | 정한 토픽의 메시지 |

업로드 파일 크기 한도는 기본 200MiB입니다(`SADE_MAX_UPLOAD_BYTES`).

## 1. 필드 매핑

연결 화면에서 정한 매핑으로 기업 필드 이름을 [로그 필드](../connect/schema.md) 이름으로 바꿉니다.

- backend가 매핑을 Vector 설정으로 만들어 넣습니다. 매핑을 바꾸면 Vector가 새 설정을 읽습니다.
- 정해진 필드 목록에 없는 필드는 저장하지 않습니다.

## 2. 정리

| 항목 | 처리 |
|---|---|
| 시각 | ISO 8601, 흔한 로그 시각 형식, 초, 밀리초, 마이크로초, 나노초 숫자를 읽어 UTC로 맞춥니다. 시간대가 없으면 `SADE_LOG_TIMEZONE`(기본 `Asia/Seoul`)으로 읽습니다 |
| 읽을 수 없는 시각 | 시각을 비우고 저장한 시각을 씁니다. 지금보다 하루 넘게 앞선 시각도 시각이 아닌 값으로 봅니다 |
| 보관 기간 | 보관 기간(기본 30일)보다 오래된 줄은 저장하지 않고 버린 수로 셉니다 |
| 메서드 | 대문자로 바꿉니다 |
| 경로 | `#` 뒤, 쿼리 문자열(`?` 뒤), 매트릭스 파라미터(`;jsessionid=...`)를 뗍니다. 전체 URL이면 경로만 남깁니다 |
| 쿼리 | 파라미터 이름만 남깁니다(최대 50개). 값은 남기지 않습니다 |
| 서버 라우트 | 서버가 맞춘 라우트(`http.route`)가 있으면 남깁니다. `:id` 모양은 `{id}`로 바꿉니다 |
| 방향 | inbound, outbound 표기를 하나로 맞춥니다. 모르는 값은 지웁니다 |
| 목적지 | 주소에서 호스트만 남깁니다. 포트는 포트 필드로, Kubernetes 서비스 이름(`orders.default.svc.cluster.local`)은 `orders`로, nginx 재시도 목록은 마지막 서버로 |
| 출발지 IP | 포트를 떼고, IPv6로 쓴 IPv4(`::ffff:10.0.0.5`)는 IPv4로 읽습니다 |
| `X-Forwarded-For` | 아래 따로 설명 |
| 빈 값 표시 | `-`, 0으로만 된 ID처럼 "없음"을 뜻하는 값은 지웁니다 |
| 숫자 필드 | 응답 코드, 포트를 숫자로 바꿉니다 |

### `X-Forwarded-For`에서 출발지 고르기

목록 가운데 IP 하나만 `network.forwarded_ip`로 남깁니다.

<div class="sade-steps" markdown>

1. 오른쪽부터 봅니다. IP가 아닌 값과 사설, 내부 주소(기업 안의 프록시)는 건너뜁니다.

2. 처음 만난 공인 IP를 클라이언트로 봅니다. 맨 왼쪽 값은 클라이언트가 마음대로 쓸 수 있어 먼저 믿지 않습니다.

3. 모두 사설 주소면 맨 왼쪽의 올바른 IP를 씁니다(내부 요청).

4. 올바른 IP가 없으면 비웁니다.

</div>

업로드한 로그 파일은 직접 연결한 쪽이 내부 주소일 때만 이 헤더를 믿습니다.

## 3. 민감 유형 찾기와 값 가리기

저장하기 전에 두 가지를 합니다. CSV는 backend가, 로그 파일, syslog, Kafka는 Vector가 같은 규칙으로 합니다.

<div class="sade-steps" markdown>

1. 민감 유형 찾기

    본문의 필드 이름과 값, 경로의 값, 쿼리의 파라미터 이름과 값을 [민감정보 규칙](sensitive-data.md)으로 검사합니다.

    찾은 유형 이름과, 요청인지 응답인지, 본문, 경로, 쿼리 중 어디인지만 남깁니다. 값과 필드 이름은 남기지 않습니다.

2. 값 가리기

    JSON 구조(키)는 두고, 본문 값은 타입으로 바꿉니다.

    | 원래 값 | 저장 값 |
    |---|---|
    | 문자열 | `<string>` |
    | 정수 | `<integer>` |
    | 실수 | `<number>` |
    | 참, 거짓 | `<boolean>` |
    | JSON이 아닌 본문 | 본문 전체를 `<string>` |

    키 이름 자체가 데이터처럼 보이면(`@`가 있음, JSON 조각, 숫자 7개 이상이 이어짐, 256자 초과) 키도 `[REDACTED_KEY]`로 바꿉니다.

</div>

```text
원래 본문  {"name":"홍길동","age":31,"premium":true,"items":[{"id":7,"price":12000}]}
저장 본문  {"name":"<string>","age":"<integer>","premium":"<boolean>","items":[{"id":"<integer>","price":"<integer>"}]}
```

- 업로드한 로그 파일은 요청에 인증 정보(Authorization, Cookie 헤더 등)가 실려 있었는지만 "있음", "없음"으로 남깁니다. 값은 남기지 않습니다.
- 샘플 화면(샘플 받기 단계)에 보이는 메시지도 Vector가 인증 헤더, 쿠키, 이메일, 카드번호, 휴대전화번호, 주민등록번호 형식을 가린 뒤에 보여 줍니다.

## 4. 저장과 중복 제거

- ClickHouse의 로그 표에 저장합니다.
- 원래 줄의 내용이 같으면 한 번만 남깁니다. 같은 파일을 다시 올려도 두 번 세지 않습니다.
- 같은 요청이라도 원래 줄이 다르면(CSV 내보내기와 Kafka 메시지처럼 형식이 다르면) 두 줄로 남습니다.
- 본문의 값만 다른 두 줄은 다른 줄로 남습니다. 가린 뒤 모양이 같아도 원래 줄 내용으로 구분합니다.

## 5. 집계 (로그 분석)

분석 시작이나 다시 분석을 누르면 analysis-worker가 저장된 로그를 읽어 두 가지 결과를 만듭니다. 저장만으로는 분석이 돌지 않습니다.

| 결과 | 내용 |
|---|---|
| 로그 API 목록 | 서비스, 메서드, 경로 틀별 호출 수, 응답 코드별 수, 최초, 마지막 호출 시각, 출발지 IP, 민감 유형 |
| 로그 흐름 | 클라이언트 → 서비스, 서비스 → 서비스, 서비스 → DB, 외부 목적지로 가는 호출과 호출 수 |

### 경로 틀 만들기

- 숫자, UUID, 이메일, 긴 토큰 같은 값 모양 구간은 `{id}`로 묶습니다.
- 같은 자리에 값 종류가 많으면(`SADE_LOG_ID_MIN_VALUES`, 기본 20) 값 모양이 아니어도 `{id}`로 봅니다.
- 서비스가 남긴 서버 라우트(`http.route`)가 있으면 그 라우트를 씁니다.
- 자세한 규칙은 [API 식별](api-identity.md)에 있습니다.

### API로 세지 않는 줄

코드나 명세에 없는 경로 가운데, 스캐너가 찔러 본 경로(`/.env`, `/wp-login.php` 등)에 400, 404, 405만 돌아온 것, 404나 405만 받은 것, 정적 파일은 API로 세지 않고 기타 관측으로 둡니다. 스캐너 경로라도 401, 403, 2xx 같은 다른 응답을 받았으면 무언가 있다는 뜻이라 API로 남깁니다. 규칙은 [API 식별](api-identity.md#observations)에 있습니다.

### 서비스 사이 호출 찾기

| 있는 필드 | 잇는 방법 |
|---|---|
| `trace.id`, `span.id`, `parent.id`, W3C `traceparent` 헤더 | 같은 요청의 단계를 ID로 잇습니다 |
| `network.direction`, `destination.address` | 보낸 호출(outbound)의 목적지로 잇습니다 |
| `http.request.id` | 두 로그의 같은 요청을 요청 ID로 맞춥니다 |

- 게이트웨이 로그와 서비스 로그에 같은 요청이 함께 찍히면 한 번만 셉니다.
- 게이트웨이가 서비스로 넘기지 않고 스스로 403, 404로 답한 요청은 서비스에 닿은 것으로 보지 않습니다.

## 6. 날짜별 집계와 보관

| 자료 | 기본 보관 | 설정 |
|---|---|---|
| 값을 가린 로그 줄 | 30일 | `SADE_LOG_RETENTION_DAYS` |
| API별 날짜별 호출 수 | 400일 | `SADE_LOG_DAILY_RETENTION_DAYS` |
| API 최초 발견, 마지막 호출 시각 | 로그 줄이 지워진 뒤에도 유지 | |

로그 줄이 보관 기간을 넘겨 지워져도 API가 언제 처음 보였고 언제 마지막으로 불렸는지는 남습니다.

## 남기지 않는 것

- 요청, 응답 본문의 값
- 쿼리 파라미터의 값
- 민감정보 값과 그 값이 있던 필드 이름
- 인증 헤더, 토큰, 비밀번호, 쿠키 값

출발지 IP, `X-Forwarded-For`에서 고른 IP 하나, 경로(쿼리 제외)는 원래 값으로 저장합니다. 경로에 개인정보가 들어가는 서비스(예: `/users/kim@example.com`)라면 경로 틀로 묶이기 전 원래 경로가 로그 표에 남습니다.
