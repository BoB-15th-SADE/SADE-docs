# 처리 순서

SADE는 코드, 명세, 로그를 각각 따로 처리해 중간 결과를 만들고, 매퍼(Mapper)가 그 중간 결과를 합쳐 화면 결과를 만듭니다. 입력 하나가 바뀌면 그 입력의 중간 결과만 새로 만들고 합치기를 다시 합니다.

<div class="sade-pipe" markdown>
<div markdown><span class="sade-pipe-title">입력</span>코드, 명세, 로그</div>
<div markdown><span class="sade-pipe-title">입력별 처리</span>스캔, 변환, 집계</div>
<div markdown><span class="sade-pipe-title">민감 판정</span>필드, 본문</div>
<div class="is-key" markdown><span class="sade-pipe-title">매핑</span>API 합치기, 노출, 우선순위</div>
<div markdown><span class="sade-pipe-title">결과</span>Inventory, Flows</div>
</div>

## 단계

| 단계 | 하는 곳 | 하는 일 | 자세히 |
|---|---|---|---|
| 코드 스캔 | code-worker | 저장소(GitHub, zip, 폴더)에서 API, 필드, 인증 판정, 서비스 사이 호출, DB 접근, 게이트웨이 경로, 개인정보 흐름을 읽고 서비스별 OpenAPI를 만듦 | [코드 스캔](code-scan.md) |
| 명세 변환 | backend, analysis-worker | backend가 원본을 검사해 저장하고, analysis-worker가 SADE 형식으로 바꿈 | [OpenAPI 명세](../connect/specs.md) |
| 로그 저장 | vector (CSV 민감 탐지는 backend) | 필드 이름을 맞추고, 민감 유형을 찾고, 값을 가린 뒤 ClickHouse에 저장 | [로그 처리와 값 가리기](log-processing.md) |
| 로그 분석 | analysis-worker | 저장한 로그를 서비스, 메서드, 경로 틀별로 집계하고 서비스 사이 호출을 모음 | [로그 처리와 값 가리기](log-processing.md) |
| 민감 판정 | code-worker | 코드와 명세 필드의 민감 유형을 정함 | [민감정보 탐지](sensitive-data.md) |
| 매핑 | analysis-worker | 서비스 이름을 맞추고 같은 API를 합침. 명세 상태, Shadow와 Zombie 상태, 노출 판정, 관리 우선순위, Flows를 만듦 | [API 식별](api-identity.md), [노출 판정](exposure.md), [관리 우선순위](../features/priority.md) |

## 언제 다시 도는지

| 일 | 이어서 도는 것 |
|---|---|
| 코드 스캔 완료 | 민감 판정 → 매핑 |
| 명세 등록, 새 버전 | 명세 변환 → 민감 판정 → 매핑 |
| 로그 분석 시작, 다시 분석 | 로그 분석 → 매핑 |
| Data Types 규칙 저장 | 민감 판정 → 매핑. 영향도만 바꾸면 매핑만 |
| Access Scope, 서비스 이름 저장 | 매핑 |

- 로그는 어떤 경로(CSV, 로그 파일, syslog, Kafka)로 들어와도 저장만 됩니다. 로그 분석은 자동으로 돌지 않고, 분석 시작이나 다시 분석을 눌러야 돕니다.
- Data Types 규칙을 바꾸면 코드와 명세 필드는 다시 판정합니다. 코드의 개인정보 흐름은 코드 스캔 때만 만들므로, 흐름까지 새 규칙으로 보려면 코드를 다시 스캔합니다.
- 매핑은 저장소마다 가장 최근에 성공한 코드 스캔, 서비스마다 가장 최근에 변환을 마친 명세, 마지막 로그 분석 결과를 씁니다. 실패한 스캔이나 변환 중인 명세는 쓰지 않습니다.

## 결과가 바뀌는 방식

- 매핑은 결과 전체를 다 만든 뒤 한 번에 바꿉니다. 만드는 도중에는 이전 결과가 보입니다.
- 매핑하는 동안 입력이나 설정이 바뀌면 그 결과는 버리고 다시 합니다.
- 매핑이 실패하면 이전 결과를 그대로 둡니다.
- 결과마다 분석 실행(run) 기록이 남습니다. 어떤 입력, 어떤 설정 버전, 어떤 우선순위 규칙 버전으로 만들었는지 함께 남깁니다.
- 화면은 마지막으로 끝난 실행을 보여 줍니다. Overview 위의 시각은 그 실행이 끝난 시각입니다.

## 판단하지 않는 것

- 요청이 실제로 막히는지(인증, 권한 검사가 운영에서 동작하는지)
- 취약점 여부, 법 위반 여부
- 수집 기간 밖의 호출, 수집하지 않은 서비스의 호출

확인하지 못한 항목은 "모름"으로 남기고 안전으로 세지 않습니다.
