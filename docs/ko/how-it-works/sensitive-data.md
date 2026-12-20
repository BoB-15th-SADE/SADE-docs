# 민감정보 탐지

SADE는 한 벌의 규칙으로 코드, 명세, 로그에서 민감정보를 찾습니다. 규칙은 기본 유형 19개와, [Data Types](../policy/data-types.md)에서 저장한 규칙을 합친 것입니다.

코드와 명세는 필드 이름과 주변 코드로, 로그는 필드 이름과 값 형식으로 찾습니다. 찾은 결과는 유형 이름만 남고 값은 남지 않습니다.

## 세 곳의 차이

| 출처 | 보는 것 | 값 검사 | 하는 곳 |
|---|---|---|---|
| 코드 | 요청, 응답 필드 선언: 이름, 위치, 같은 객체의 다른 필드, 형식 선언 | 하지 않음 (코드에는 값이 없음) | code-worker |
| 명세 | 명세 스키마의 필드 이름과 `format` | 하지 않음 (예시 값은 쓰지 않음) | code-worker |
| 로그 (CSV) | 본문 JSON의 키와 값, 경로의 값, 쿼리의 이름과 값 | 함 | backend, 저장 전 |
| 로그 (로그 파일, syslog, Kafka) | 위와 같음 | 함 | Vector, 저장 전 |

- 코드와 명세는 필드 이름으로만 찾습니다. 값 규칙은 쓰지 않습니다.
- 로그는 필드 이름과 값 형식 중 하나라도 맞으면 찾은 것으로 봅니다.
- 로그는 API 단위로 유형을 기록합니다. 요청인지 응답인지, 본문, 경로, 쿼리 중 어디인지는 남기지만 어느 필드에서 나왔는지는 남기지 않습니다.
- 코드는 이 판정 말고도, 요청 값이 어디로 가는지 따라가는 [개인정보 흐름](code-scan.md)을 만듭니다.

## 필드 이름 비교

필드 이름은 같은 방식으로 정리한 뒤 비교합니다.

<div class="sade-steps" markdown>

1. camelCase를 나눕니다.

2. 소문자로 바꿉니다.

3. 글자와 숫자 외 문자를 모두 지웁니다.

</div>

그래서 `phoneNumber`, `phone_number`, `phone-number`, `PHONE NUMBER`, `phone.number`가 모두 같은 이름(`phonenumber`)이 됩니다.

기본은 정리한 이름이 규칙의 이름과 똑같을 때만 맞습니다. 예외는 코드의 개인정보 흐름 출발점입니다. 아래 "변형 이름"을 봅니다.

## 유형과 규칙

| 유형 | 분류 | 필드 이름 예 | 값 규칙 (로그) | 기본 영향도 |
|---|---|---|---|---|
| NAME | 개인정보 | `full_name`, `first_name`, `last_name` | | 중간 |
| EMAIL | 개인정보 | `email`, `email_address`, `user_email` | 이메일 형식 | 중간 |
| PHONE | 개인정보 | `phone`, `mobile`, `telephone` | 국내 휴대, 지역, 대표번호 형식 | 중간 |
| ADDRESS | 개인정보 | `address`, `shipping_address` | | 중간 |
| RRN | 개인정보 | `rrn`, `jumin`, `resident_no` | 주민등록번호 형식과 생년월일 검사 | 높음 |
| FOREIGN_ID | 개인정보 | `foreign_id`, `alien_reg_no` | 외국인등록번호 형식과 생년월일 검사 | 높음 |
| CI, DI | 개인정보 | `ci`, `conn_info`, `di`, `dup_info` | | 중간 |
| DRIVER_LICENSE | 개인정보 | `driver_license_no` | | 높음 |
| PASSPORT | 개인정보 | `passport_no` | | 높음 |
| BIRTH_DATE | 개인정보 | `birth_date`, `dob`, `brth_ymd` | | 중간 |
| ACCOUNT_NO | 금융 | `account_no`, `bank_account` | | 중간 |
| CARD_NO | 금융 | `card_no`, `pan` | 13~19자리, Luhn 검사 통과, 주민번호 모양 제외 | 중간 |
| PASSWORD | 인증 정보 | `password`, `pwd` | | 높음 |
| ACCESS_TOKEN | 인증 정보 | `access_token`, `bearer_token` | JWT 형식 | 높음 |
| REFRESH_TOKEN | 인증 정보 | `refresh_token` | | 높음 |
| API_KEY | 인증 정보 | `api_key`, `x_api_key` | | 높음 |
| SESSION_COOKIE | 인증 정보 | `session_id`, `jsessionid` | | 높음 |
| SECRET | 인증 정보 | `client_secret`, `private_key` | | 높음 |

- 값 규칙은 6개 유형(EMAIL, PHONE, RRN, FOREIGN_ID, CARD_NO, ACCESS_TOKEN)에만 있습니다. 나머지 유형은 필드 이름으로만 찾습니다.
- 기본 영향도는 [관리 우선순위](../features/priority.md)에 쓰는 값입니다. 인증 정보 전체와 RRN, FOREIGN_ID, DRIVER_LICENSE, PASSPORT가 높음, 나머지 개인정보와 금융이 중간입니다. Data Types에서 유형마다 높음, 중간, 낮음으로 바꿀 수 있습니다.

## 저장한 규칙

Data Types에서 저장한 규칙은 기본 규칙과 함께 씁니다.

| 규칙 | 적용 | 동작 |
|---|---|---|
| 유형 켜고 끄기 | 코드, 명세, 로그 | 끈 유형은 찾지 않음 |
| 필드 이름 규칙 | 코드, 명세, 로그 | 그 이름이면 그 유형. 코드에서는 아래 문맥 판정을 건너뛰고 그대로 판정. 필드 타입을 읽지 못한 필드도 판정 |
| 필드 이름 규칙의 "정확히 일치만" | 코드 흐름 출발점 | 켜면 그 이름과 똑같은 필드만 잡음(대소문자와 `-`, `_` 차이는 무시). `userEmail` 같은 변형은 잡지 않음 |
| 값 규칙 | 로그만 | 값 전체가 패턴과 맞아야 함 |
| 기본 규칙 바꾸기 | 규칙마다 | 기본 규칙의 이름 목록, 패턴을 바꾸거나 끔 |

규칙을 저장하면 가장 최근 코드 스캔과 명세의 필드를 다시 판정하고 매핑을 다시 합니다. 영향도만 바꾸면 매핑만 다시 합니다.

## 코드에서만 쓰는 판정

??? info "문맥 판정"

    기본 이름만으로 정하기 어려운 필드는 주변을 한 번 더 봅니다. 사람이 저장한 필드 이름 규칙에는 쓰지 않습니다.

    | 경우 | 판정 |
    |---|---|
    | `name` 하나만 있는 필드 | 사람을 뜻하는 객체(회원, 고객 등) 안에 있거나 옆에 사람 필드가 있을 때만 NAME. 상품, 파일, 서버 객체 안의 `name`은 제외 |
    | `<역할>_name` | `customer_name`, `user_name`처럼 사람 역할이 붙으면 NAME |
    | `address` | 우편 주소 문맥(street, city, zip)이 있을 때. 사람이 아닌 객체 안이면 제외 |
    | `number` | 환불, 결제, 정산, 은행 객체 안이거나 `bank_code` 같은 필드 옆일 때 ACCOUNT_NO |
    | `<수식어>_phone`, `<수식어>_password` | `home_phone`, `new_password`처럼 수식어가 붙어도 같은 유형 |
    | 형식 선언 | `format: email`, `format: password` 같은 선언을 근거로 씀 |
    | Authorization 헤더 | bearer 인증을 선언한 API에서만 ACCESS_TOKEN |
    | Cookie, Set-Cookie 헤더 | 헤더 전체를 SESSION_COOKIE로 보지 않음 |

    더 가까운 문맥이 먼저입니다. 예를 들어 회원 객체 안의 상품 객체에 있는 `name`은 상품 이름으로 봅니다.

??? info "변형 이름 (개인정보 흐름 출발점만)"

    코드의 개인정보 흐름은 출발점을 찾을 때 조금 넓게 봅니다. 필드 판정, 명세, 로그는 이 규칙을 쓰지 않습니다.

    - 이름의 끝 단어가 규칙 이름과 같으면 맞습니다. 예: `newEmail`, `userPhone`
    - 뒤에 `no`, `number`, `address`, `value`, `text` 같은 단어가 더 붙어도 맞습니다. 예: `phoneNo`, `emailAddress`
    - `verified`, `count`, `hash`, `domain`, `code`, `token` 같은 단어가 붙으면 값이 아니므로 맞지 않습니다. 예: `emailVerified`, `phoneCountryCode`
    - `name`, `ci`, `di`, `pan`, `id`, `key`, `code`, `number` 같은 짧거나 흔한 이름은 필드 이름 전체일 때만 맞습니다. `fileName`, `orderId`는 잡지 않습니다.
    - 참, 거짓이나 숫자 타입으로 선언한 필드는 제외합니다.

    이 목록은 흔한 오탐을 막기 위해 정한 좁은 규칙입니다. 저장한 규칙에 "정확히 일치만"을 켜면 그 이름은 변형으로 잡지 않습니다.

## 결과를 쓰는 곳

| 화면 | 쓰는 방식 |
|---|---|
| Inventory | Sensitive Type 필터 |
| API 상세 필드 탭 | 필드, 위치, 유형, 출처(Code, Spec, Log). 로그 유형은 필드 없이 따로 |
| 관리 우선순위 | 민감정보 신호와 유형별 영향도 |
| Flows | 노드와 API의 민감 유형, 민감 데이터 흐름 보기 |
| Overview | Sensitive Types, Sensitive APIs 수 |

## 한계

- 이메일, 전화번호 형식이 맞아도 실제 존재하거나 개인 소유인지는 확인하지 않습니다.
- 카드번호는 발급 여부를, 주민등록번호는 실제 발급 여부를 확인하지 않습니다.
- 토큰은 서명이나 유효 기간을 확인하지 않습니다.
- 자유 문장 안의 이름, 주소는 찾지 않습니다.
- 찾지 못한 것이 없다는 증명은 아닙니다. 본문이 없는 로그, 해석하지 못한 필드는 검사하지 못합니다.
- 저장한 로그는 저장할 때의 규칙으로 판정한 결과입니다. 규칙이 바뀌어도 이미 저장한 로그를 다시 검사하지 않습니다. 새 규칙으로 보려면 로그를 다시 수집합니다.
- 코드의 개인정보 흐름은 코드 스캔 때 만듭니다. 규칙을 바꾼 뒤 흐름까지 새 규칙으로 보려면 코드를 다시 스캔합니다.

유형 목록과 규칙은 [Data Types](../policy/data-types.md) 화면에서 봅니다.
