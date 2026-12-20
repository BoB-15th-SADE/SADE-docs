# OpenAPI 명세

Connect > Specifications에서 기업이 관리하는 OpenAPI 명세를 등록합니다. 등록한 명세는 Inventory의 `Spec` 출처가 되고, 명세에 없는 API(Spec 누락, 로그에서만 발견)를 가리는 기준이 됩니다.

<div class="sade-slides sade-walk" markdown>

<div class="sade-slide" markdown data-title="명세 추가" data-spot="89,4.39,6.97,3.78" data-url="/#/specs">

<p class="sade-say">Connect > Specifications에서 명세 추가를 누릅니다.</p>

[![명세 추가](../../assets/screens/w-specs-1.png){ loading=lazy }](../../assets/screens/w-specs-1.png)

</div>

<div class="sade-slide" markdown data-title="파일 고르기" data-spot="25.16,52.94,49.69,3.78" data-url="/#/specs">

<p class="sade-say">파일 업로드를 고른 상태에서 OpenAPI JSON 파일을 고릅니다. 여러 개를 함께 고를 수 있습니다.</p>

[![파일 고르기](../../assets/screens/w-specs-3.png){ loading=lazy }](../../assets/screens/w-specs-3.png)

</div>

<div class="sade-slide" markdown data-title="서비스 이름" data-spot="25.16,38.54,49.69,3.78" data-url="/#/specs">

<p class="sade-say">파일마다 서비스명 칸이 생깁니다. 코드 스캔과 같은 서비스 이름을 넣습니다.</p>

[![서비스 이름](../../assets/screens/w-specs-2.png){ loading=lazy }](../../assets/screens/w-specs-2.png)

</div>

<div class="sade-slide" markdown data-title="업로드" data-spot="25.16,68.42,49.69,3.78" data-url="/#/specs">

<p class="sade-say">업로드를 누릅니다. 파일을 고르기 전에는 버튼이 꺼져 있습니다.</p>

[![업로드](../../assets/screens/w-specs-4.png){ loading=lazy }](../../assets/screens/w-specs-4.png)

</div>

</div>

## 명세로 채워지는 것

| 결과 | 설명 |
|---|---|
| Spec 등록 여부 | API마다 등록됨, Spec 누락, 로그에서만 발견. API 상세의 Spec 비교에 나옵니다 |
| 명세의 인증 선언 | operation이나 문서 전체의 `security`. 코드의 인증 선언과 다르면 Inventory 인증 열이 Mismatch가 되고 관리 우선순위 근거가 됩니다 |
| 필드 차이 | 명세와 코드의 요청, 응답 필드가 다르면 관리 우선순위 근거가 됩니다 |
| 필드의 민감 유형 | 명세 필드 이름으로 찾은 민감 유형 |
| 폐기 예정 | `deprecated: true`인 operation은 폐기 예정으로 표시합니다 |
| Base URL | 명세 `servers`의 도메인 |

## 준비

| 조건 | 내용 |
|---|---|
| 형식 | OpenAPI 3.0.x, 3.1.x JSON (UTF-8). YAML과 Swagger 2.0은 JSON 3.x로 바꿔 올립니다 |
| 크기 | 파일 하나에 2 MiB 이하 |
| 참조 | 다른 파일을 가리키는 `$ref`는 거절합니다. 한 파일로 묶어 올립니다 |
| 서비스 이름 | 코드 스캔의 서비스 이름과 같게 넣습니다. 이름이 다르면 같은 API가 두 서비스로 나뉩니다 |

YAML이나 Swagger 2.0 파일은 공개된 변환 도구(예: `swagger2openapi`, `yq`)로 바꿉니다. 여러 파일로 나뉜 명세는 `redocly bundle` 같은 도구로 한 파일로 묶습니다.

키가 겹치는 JSON, `x-sade`로 시작하는 확장 필드, OpenAPI 검사기를 통과하지 못하는 문서도 거절합니다.

??? note "다른 팀에 요청할 것: 개발 팀"

    서비스마다 명세 파일을 받습니다.

    ```text
    [요청] 서비스별 OpenAPI 명세 파일 공유

    - 용도: 사내 설치형 API 점검 도구(SADE)에서 명세에 없는 API를 찾습니다.
    - 받을 것: 서비스마다 OpenAPI 3.0 또는 3.1 JSON 파일 한 개 (2 MiB 이하, 외부 $ref 없이 한 파일로)
    - 서비스 이름: 각 파일이 어떤 서비스의 명세인지 알려 주세요. 코드의 spring.application.name과 같으면 가장 좋습니다.
    - 파일 대신 명세 JSON 파일을 모아 둔 내부 웹 디렉터리 주소로 받을 수도 있습니다.
    ```

## 1. 파일로 등록

<div class="sade-steps" markdown>

1. Connect > Specifications에서 명세 추가를 누릅니다.

2. 파일 업로드를 고릅니다.

3. OpenAPI JSON 파일을 고릅니다. 여러 파일을 한 번에 고를 수 있습니다.

4. 파일마다 서비스명을 확인합니다. 문서의 `info.title`이 코드 스캔의 서비스 이름과 같으면 그 이름이, 아니면 파일 이름(`.json` 뺀 것)이 채워집니다. 코드 스캔을 했다면 Inventory의 Service 열에 나온 이름 그대로 씁니다.

5. 업로드를 누릅니다. 파일 업로드 결과 창에 파일마다 결과가 나옵니다.

6. 목록의 상태가 변환 완료인지 봅니다. 끝나면 매핑이 자동으로 다시 돕니다.

</div>

- 서비스명이 이미 등록한 명세와 같으면 "기존 등록 명세의 새 버전으로 추가됩니다."가 나옵니다.
- 서비스명은 파일마다 달라야 합니다.

## 2. 웹 디렉터리에서 가져오기

명세 JSON 파일을 모아 둔 웹 디렉터리가 있으면 파일 대신 그 주소에서 한 번에 가져옵니다. 디렉터리는 `.json` 파일 링크가 있는 HTML 목록 페이지여야 합니다.

<div class="sade-steps" markdown>

1. 서버 관리자가 `.env`에 가져올 디렉터리 주소를 정확히 적고 SADE를 다시 시작합니다. 주소는 `/`로 끝나야 합니다.

    ```bash
    SADE_SPEC_FETCH_ALLOWED_DIRECTORIES=http://specs.internal.example:8080/spec/
    ```

2. 명세 추가에서 URL에서 가져오기를 고릅니다.

3. 명세 디렉터리 주소에 허용한 주소를 넣고 명세 찾기를 누릅니다.

4. 찾은 `.json` 파일 중 가져올 것을 체크하고 파일마다 서비스명을 확인합니다. 처음에는 파일 이름이 채워집니다.

5. 선택한 명세 가져오기를 누릅니다. 디렉터리 가져오기 결과 창에 파일마다 결과가 나옵니다. 내용이 같은 파일은 변경 없음으로 나옵니다.

</div>

| 설정 | 받는 주소 |
|---|---|
| `SADE_SPEC_FETCH_ALLOWED_DIRECTORIES` | 내부 디렉터리. 이름이 사설 주소(10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 100.64.0.0/10, fc00::/7)로 풀려야 합니다 |
| `SADE_SPEC_FETCH_ALLOWED_PUBLIC_DIRECTORIES` | 공개 디렉터리. `https`만 받고, 이름이 공인 주소로 풀려야 합니다 |

- 기본은 둘 다 비어 있어 가져오지 않습니다. 목록에 적은 주소와 글자까지 같아야 합니다. 여러 개는 쉼표로 나눕니다.
- `localhost`, 리다이렉트, 인증이 필요한 주소는 받지 않습니다.
- 주소에 토큰, 비밀번호, 쿼리(`?`)를 넣지 않습니다.
- 디렉터리 목록은 256 KiB, 파일은 20개까지입니다.

## 3. 목록 확인

| 탭 | 내용 | 출처 표시 |
|---|---|---|
| 등록한 명세 | 직접 올리거나 가져온 명세. 서비스, 버전, 출처, API 수, 상태(변환 대기, 변환 완료, 실패), 업데이트 시각 | `Spec` |
| 코드에서 만든 명세 | 코드 스캔이 서비스마다 만든 명세. 서비스, 저장소, 커밋, 오퍼레이션, 스캔 시각 | `Code` |
| 명세와 코드 차이 | 같은 서비스에 두 명세가 다 있을 때, 한쪽에만 있는 API와 파라미터, 요청과 응답 본문 필드, 성공 응답 코드의 차이 | |

- 두 목록은 서로 덮어쓰지 않습니다.
- 코드에서 만든 명세는 Spec 등록 판정의 기준으로 쓰지 않습니다. 코드에 있는 API가 모두 등록됨으로 보이는 일을 막기 위해서입니다.
- 등록한 명세 줄을 누르면 명세 상세가 열립니다. 원본과 변환한 명세를 내려받을 수 있습니다.

### 명세 상세에서 할 수 있는 것

- 서비스명 수정: 연필 아이콘으로 등록한 명세의 서비스 이름을 바꿉니다. 저장하면 API 분석 결과를 다시 만듭니다.
- 합칠 만한 서비스: 다른 서비스와 메서드, 경로가 많이 겹치면 후보로 나옵니다. "{서비스}로 합치기"를 눌러야 합칩니다. 직접 고르기 전에는 합치지 않습니다.
- operationId가 같은 API가 있으면 안내가 나옵니다. SADE는 메서드와 경로로 API를 구분하므로 분석 결과에는 영향이 없습니다.

## 4. 결과 확인

명세를 등록한 서비스는 API 상세의 Spec 비교에 Spec 등록 여부가 나옵니다.

| 영어 화면 | 한국어 화면 | 뜻 | 할 일 |
|---|---|---|---|
| Documented | 등록됨 | 등록한 명세에 있음 | |
| Undocumented | Spec 누락 | 서비스에 명세는 있지만, 이 API는 코드나 로그에만 있음 | 명세에 추가할지, 쓰지 않는 API인지 확인 |
| Log only | 로그에서만 발견 | 서비스에 코드나 명세는 있지만, 이 API는 로그에서만 보임 | 관리 대장에 없는 API인지, 게이트웨이 경로 차이인지 확인 |
| — | — | 비교하지 않음. 서비스에 코드도 명세도 없거나, 로그에만 있고 2xx 응답이 한 번도 없음 | 명세 등록이나 코드 스캔 |

- Inventory의 상태 열에는 Shadow와 Zombie가 나옵니다. 호출되지만 명세나 코드에 없으면 Shadow, 명세나 코드에 있지만 로그에 호출이 없으면 Zombie입니다.
- 폐기 예정으로 표시된 API가 아직 호출되면 Zombie가 됩니다.
- 로그에서만 보인 경로라도 응답이 모두 404나 405면 Shadow로 올리지 않습니다. 없는 경로를 두드린 호출로 봅니다.

## 새 버전 올리기와 지우기

- 같은 서비스의 새 명세는 등록한 명세 목록 줄 끝의 명세 갱신 아이콘으로 올립니다. 가장 최근 명세가 기준이 됩니다.
- 명세 삭제 아이콘은 그 서비스의 등록 명세와 올린 모든 버전, 연결된 분석 결과를 지웁니다.
- 명세의 `servers` 경로(예: `http://host/shop`의 `/shop`)는 `paths` 앞에 붙여 비교합니다. 코드의 context path와 맞추기 위해서입니다. `servers`가 여럿이면 로그에서 가장 많이 보인 경로를 씁니다.
