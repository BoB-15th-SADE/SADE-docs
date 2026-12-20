# 샘플 로그로 첫 결과 보기

설치를 마쳤다면 샘플 CSV 하나로 Inventory, 관리 우선순위, Flows가 채워지는 과정을 확인합니다.

기업 로그를 받기 전에 화면과 매핑 방식을 익히는 용도입니다. 10분 정도 걸립니다.

## 준비

- [설치와 첫 연결](quickstart.md)의 3단계(확인)까지 끝낸 SADE
- 샘플 파일 [sade-sample-access.csv](../../assets/samples/sade-sample-access.csv) (머리글과 15행, 가상 데이터)

샘플은 서비스 3개(order-service, member-service, payment-service)의 접근 로그입니다. 출발지 IP는 문서용 대역(`203.0.113.0/24`)과 사설 대역(`10.0.0.0/8`)을 씁니다.

```text
time,svc,method,path,status,src_ip,host,req_body
2026-11-16T09:00:01+09:00,order-service,GET,/api/orders/1001,200,203.0.113.10,order-1,
2026-11-16T09:01:09+09:00,member-service,PUT,/api/members/me,200,203.0.113.10,member-1,"{""email"":""user01@example.com"",""phone"":""010-0000-0000""}"
2026-11-16T09:03:10+09:00,payment-service,POST,/api/payments,200,10.0.2.15,pay-1,"{""order_id"":1001,""card_no"":""4111111111111111""}"
```

!!! warning "샘플 날짜를 오늘 근처로 바꿔 올립니다"
    샘플의 날짜는 2026-11-16입니다. 보관 기간(기본 30일)보다 오래된 행은 저장하지 않습니다. 날짜가 30일보다 오래됐다면 `time` 열의 날짜를 오늘 근처로 바꿔 올립니다.

<div class="sade-slides" markdown>

<div class="sade-slide" markdown data-title="열 지정">

[![열 지정](../../assets/screens/w-csv-3.png){ loading=lazy }](../../assets/screens/w-csv-3.png)

<small>샘플 CSV를 올린 직후 추천된 열 (이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="완료">

[![완료](../../assets/screens/w-csv-6.png){ loading=lazy }](../../assets/screens/w-csv-6.png)

<small>저장된 행 수와 분석 시작 (이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="결과">

[![결과](../../assets/screens/w-csv-7.png){ loading=lazy }](../../assets/screens/w-csv-7.png)

<small>분석이 끝난 화면 (이전 화면)</small>

</div>

</div>

## 1. 파일 올리기

<div class="sade-steps" markdown>

1. 왼쪽 메뉴에서 Connect > Log Sources를 엽니다. 한국어 화면에서는 연동 > 로그 소스입니다.

2. 소스 추가 탭에서 CSV 파일 줄의 로그 파일 업로드를 누릅니다.

3. CSV 또는 로그 파일 선택으로 샘플 파일을 고릅니다.

    화면 위에 단계 표시가 나옵니다: 파일 선택 → 열 지정 → 완료

</div>

## 2. 열 지정

SADE가 열 이름을 보고 열을 추천합니다. 추천이 비었거나 다르면 아래처럼 고릅니다. 각 줄 오른쪽에 첫 행의 값이 보입니다.

| 샘플 열 | 화면 이름 | 로그 필드 | 놓인 곳 | 쓰임 |
|---|---|---|---|---|
| `time` | 요청 시각 | `@timestamp` | 필수 | 호출 시각 |
| `svc` | 서비스명 | `service.name` | 필수 | 서비스 이름 |
| `method` | 메서드 | `http.request.method` | 필수 | 메서드 |
| `path` | 요청 경로 | `url.path` | 필수 | 경로 |
| `status` | 상태 코드 | `http.response.status_code` | 필수 | 응답 코드 |
| `src_ip` | 클라이언트 IP | `client.ip` | 권장 | 접근 범위(외부 노출, 내부) 판정 |
| `host` | | `host.name` | 더 정확하게 보기 | 서버 이름 |
| `req_body` | | `http.request.body.content` | 더 정확하게 보기 | 민감정보 탐지 |

- 필수 다섯 칸은 꼭 채웁니다. 비어 있으면 저장하지 않고 그 칸을 파란색으로 표시합니다. 파일에 그런 열이 없으면 고정값을 골라 값을 직접 적습니다.
- 권장 칸의 방향, 보낸 곳 (upstream)은 샘플에 없으니 비워 둡니다.
- 나머지는 더 정확하게 보기를 펼쳐 고릅니다.
- 다 고르면 저장하고 다음을 누릅니다.

## 3. 완료

"15행 저장됨"처럼 저장된 행 수가 나옵니다. 분석 시작을 누릅니다.

Inventory와 Flows를 만드는 동안 진행 표시가 나오고, 끝나면 찾은 API 목록이 나옵니다. 진행 중에는 이전 결과가 그대로 보입니다.

보관 기간보다 오래된 행이 있으면 "15행: 보관 기간(30일) 초과로 저장 제외"처럼 그 행 수를 따로 알려 줍니다.

## 4. 결과 보기

<div class="sade-steps" markdown>

1. Overview

    API 자산, 우선순위 P1 + P2, 외부 접근 API, Sensitive API, Shadow API, Zombie API 수가 나옵니다. 로그만 넣었으므로 코드와 명세에서 오는 근거는 비어 있습니다.

2. Inventory

    - `/api/orders/1001`, `/api/orders/1002`처럼 값만 다른 경로가 `/api/orders/{id}` 한 줄로 묶입니다.
    - 출처 열에는 `로그`만 표시됩니다.
    - `203.0.113.x`에서 불린 API는 접근 범위가 외부 노출, `10.x`에서만 불린 API는 내부입니다.

3. 관리 우선순위

    `PUT /api/members/me`를 누르고 패널의 전체 화면을 누른 뒤 우선순위 근거 탭을 엽니다.

    - 판정: 등급과 이유, 그리고 데이터 영향도, 외부 도달, 익명 호출, DB 쓰기, 민감 응답의 값
    - 데이터 영향도: 본문의 `email`, `phone`에서 찾은 민감정보 유형
    - 익명 호출, DB 쓰기: 코드가 없어 미확인
    - 등급 기준: P1~P5의 조건 가운데 이 API가 맞은 줄이 굵게 표시됩니다
    - 확인하지 못한 것: 자료를 더 붙이면 판정이 바뀔 수 있는 항목

    근거가 모자라 등급을 정하지 못한 API는 `—`(미평가)로 남습니다.

4. Flows

    서비스 맵에서 Clients 노드(Public Clients, 내부 Clients처럼 접근 범위별로 나뉨)가 세 서비스를 부르는 선과 호출 수가 보입니다. 샘플에는 서비스 사이 호출 로그가 없어 서비스끼리 잇는 선은 없습니다.

</div>

## 다음 단계

샘플에서 비어 있던 근거는 다른 자료를 붙이면 채워집니다.

| 붙일 자료 | 채워지는 것 | 안내 |
|---|---|---|
| 소스 코드 | 인증 근거(익명 호출), DB 쓰기, 핸들러 위치, 서비스 사이 호출, 담당자 | [소스 코드](../connect/code.md) |
| OpenAPI 명세 | 명세 등록 여부, 명세와 코드의 인증, 필드 비교 | [OpenAPI 명세](../connect/specs.md) |
| 기업 로그 | 실제 호출, 접근 범위, 민감정보 유형 | [로그 연결 방식](../connect/logs.md) |
| 내부 대역 | 내부, 협력사 구분 | [Access Scope](../policy/access-scope.md) |

Shadow(호출되지만 명세나 코드에 없음)와 Zombie(명세나 코드에 있지만 호출 없음)는 코드나 명세를 로그와 함께 넣어야 판정합니다.

샘플로 저장한 로그는 보관 기간이 지나면 지워집니다. 바로 지우려면 로그 파일 업로드 화면의 최근 업로드에서 데이터 삭제를 누릅니다.
