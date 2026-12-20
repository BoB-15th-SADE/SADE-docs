# 점검 흐름

보안 담당자가 SADE로 API를 점검하는 순서입니다. 자료 연결에서 시작해 담당자에게 넘길 목록을 만드는 데까지 7단계입니다.

<div class="sade-pipe" markdown>
<div class="is-key" markdown><span class="sade-pipe-title">1. 연결</span>코드, 명세, 로그</div>
<div markdown><span class="sade-pipe-title">2. 범위 확인</span>Overview</div>
<div markdown><span class="sade-pipe-title">3. 고르기</span>P1, P2, Shadow</div>
<div markdown><span class="sade-pipe-title">4. 근거 확인</span>API 상세</div>
<div markdown><span class="sade-pipe-title">5. 빈칸 채우기</span>빠진 자료</div>
<div markdown><span class="sade-pipe-title">6. 경로 보기</span>Flows</div>
<div class="is-key" markdown><span class="sade-pipe-title">7. 넘기기</span>조치 요청서, 엑셀, 알림</div>
</div>

## 1. 자료 연결

코드, 명세, 로그 순서로 연결하기를 권합니다. 코드 스캔의 서비스 이름이 기준이 되어, 명세와 로그의 서비스 이름을 맞추기 쉽습니다.

| 순서 | 할 일 | 안내 |
|---|---|---|
| 1 | GitHub 저장소 스캔, 또는 zip 파일이나 폴더 올리기 | [소스 코드](../connect/code.md) |
| 2 | 기업 OpenAPI 명세 등록. 서비스 이름은 코드 스캔 결과와 같게 | [OpenAPI 명세](../connect/specs.md) |
| 3 | 하루치 로그를 파일로 올려 매핑 확인 | [로그 파일 업로드](../connect/logs-csv.md) |
| 4 | syslog나 Kafka로 계속 수집 | [syslog](../connect/logs-syslog.md), [Kafka](../connect/logs-kafka.md) |
| 5 | 내부 대역, 협력사 대역 입력. 필요하면 Zombie 판정의 최소 관측 기간 지정 | [Access Scope](../policy/access-scope.md) |

자료가 하나만 있어도 결과는 나옵니다. 자료가 적을수록 미확인 항목과 미평가 API가 많습니다.

## 2. 범위 확인 (Overview)

[Overview](../features/overview.md)에서 이번 분석이 어디까지 봤는지 확인합니다.

- API 자산: 찾은 API 전체 수
- 우선순위 P1 + P2, 외부 접근 API, Sensitive API: 먼저 볼 API의 규모
- Shadow API, Zombie API: 관리 대장과 맞지 않는 API 수
- 우선순위 분포: 등급별 수와 미평가 수

미평가가 많으면 5단계(빈칸 채우기)를 먼저 합니다.

## 3. 먼저 볼 API 고르기 (Inventory)

[Inventory](../features/inventory.md)는 기본으로 관리 우선순위가 높은 API부터 정렬됩니다.

<div class="sade-steps" markdown>

1. 관리 우선순위 필터에서 P1, P2를 고릅니다. Overview의 우선순위 P1 + P2 칸을 눌러도 같은 목록이 열립니다.

2. 같은 등급 안에서는 접근 범위가 외부 노출인 API, 민감정보가 있는 API를 먼저 봅니다.

3. 확인하지 못한 항목이 남은 API는 자료를 붙이면 등급이 바뀔 수 있습니다. 따로 표시해 둡니다.

</div>

관리 대장에 없는 API는 목록 위의 Shadow API 칸을, 호출되지 않는 API는 Zombie API 칸을 누르거나 상태 필터를 씁니다. 목록의 상태 값에 마우스를 올리면 빠진 자료와 할 일이 나옵니다.

## 4. 근거 확인 (API 상세)

API를 누르고 패널의 전체 화면을 누릅니다. [API 상세](../features/api-details.md)의 탭마다 확인할 것이 다릅니다.

| 탭 | 확인할 것 |
|---|---|
| 요약 | 핵심 정보(서비스, 파일 위치, 호출 수, 마지막 호출, 담당자, 공식 명세 등록), 명세와 다른 점. 추가 정보의 DB 접근, 개인정보 흐름, 응답 코드 |
| 필드 | 요청, 응답 필드와 타입, 출처, 필드마다 찾은 민감정보 |
| 우선순위 근거 | 판정(등급, 이유, 데이터 영향도, 외부 도달, 익명 호출, DB 쓰기, 민감 응답), 등급 기준, 확인하지 못한 것 |

판정에 쓰인 근거 하나하나가 맞는지 확인합니다.

예를 들어 외부 도달이 확인으로 나왔다면 어떤 주소에서 불렸는지, 그 주소가 실제로 기업 밖인지 봅니다. 기업 대역이 외부로 잡혔다면 Access Scope의 내부 목록에 대역을 넣고 다시 분석합니다.

## 5. 빈칸 채우기

우선순위 근거 탭의 "확인하지 못한 것"이 무엇을 채우면 판정이 바뀌는지 알려 줍니다.

| 빠진 자료 | 채우는 방법 |
|---|---|
| 외부 도달 미확인 | 로그에 `client.ip` 매핑, Access Scope 대역 입력 |
| 데이터 영향도 미확인 | 코드 스캔, 로그 본문 매핑 |
| 익명 호출 미확인 | 코드 스캔 |
| DB 쓰기 미확인 | 코드 스캔 |
| 명세 비교 불가 | 같은 서비스 이름으로 명세 등록 |

자료를 넣으면 화면 위에 안내가 나옵니다. 분석이 끝나 새 결과 보기가 나오면 누르고, 입력이 바뀌었다는 안내와 다시 분석이 나오면 다시 분석을 누릅니다. 그 뒤 3단계로 돌아가 등급이 바뀐 API를 확인합니다.

## 6. 경로 보기 (Flows)

[Flows](../features/flows.md)에서 고른 API가 어디서 불리고 어디로 이어지는지 봅니다.

<div class="sade-steps" markdown>

1. Inventory 패널이나 API 상세에서 흐름에서 보기를 누릅니다. [API별 흐름](../features/flows.md#api)에서 그 API의 영향 범위가 열립니다.

2. 유입 경로와 연계 대상에서 이 API를 부르는 쪽, 이 API가 닿는 테이블과 경로상 민감정보를 봅니다.

3. 서비스 맵에서 민감정보 버튼을 켜고 민감정보 유형을 골라, 그 정보가 외부 목적지나 DB로 가는 길을 확인합니다.

</div>

## 7. 담당자에게 넘기기

보고서나 메일 첫머리에 분석 범위를 적습니다. 결과는 연결한 자료와 분석한 기간 안에서만 맞습니다.

| 적을 것 | 확인하는 곳 |
|---|---|
| 분석이 끝난 시각 | Overview 위쪽의 최근 분석 완료 |
| 로그 기간 | Inventory 상태 값의 서비스 로그 관측 기간, API 상세 요약의 마지막 호출 |
| 연결한 자료 | 코드 저장소, 등록한 명세, 로그 소스 |
| 미평가 API 수 | Overview의 우선순위 분포 |

- [Assessment](../features/assessments.md)에서 취약으로 나온 점검을 열고, 넣을 API를 체크해 조치 요청서 복사를 누릅니다. 점검 하나에 API 여럿이 묶여 한 번에 복사되며, 문제, API별 근거, 안내서 근거, 조치 방법이 들어 있습니다. 보내기 전에 내용을 확인합니다.
- Inventory에서 필터를 건 상태로 엑셀 내려받기를 누릅니다. 요약(등급별 API 수, 가장 많은 API를 막는 빠진 자료), 관리 우선순위 순 목록, 인벤토리 세 시트가 내려옵니다.
- API 상세 요약의 담당자(CODEOWNERS, 없으면 마지막 수정자)로 담당 팀을 찾습니다. 맞지 않으면 담당자 변경으로 고칩니다.
- 새 P1을 담당자에게 바로 알리려면 SADE AI > Configuration의 알림 연동에서 Slack 자동 알림을 켭니다. [P1 알림](../features/priority.md#notify)
- 조치 방법이 회사 환경에 맞는지 궁금하면 점검의 AI에게 묻기로 [SADE AI 채팅](../features/assessments.md#chat)에 묻습니다.
- 다음 점검 때 같은 필터로 다시 내려받아 등급 변화를 비교합니다.

!!! note "SADE가 판정하지 않는 것"
    관리 우선순위는 검토 순서입니다. 다음 분석에서 P1이 사라져도 조치가 끝났다는 뜻은 아닙니다.

    [점검](../features/assessments.md)의 취약은 수집한 자료로 본 판정 기준 미충족입니다. 안내서 점검 89개 가운데 SADE가 자료로 판정하는 것은 14개이고, 나머지는 회사 자료로 확인합니다. 취약점 여부와 법 위반 여부는 담당자 확인과 별도 점검으로 판단합니다. SADE AI 채팅의 답도 참고 의견입니다.
