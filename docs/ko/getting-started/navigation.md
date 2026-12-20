# 화면 둘러보기

처음 열면 화면이 영어로 나옵니다. 왼쪽 메뉴 아래 EN, 한국어 버튼으로 언어를 바꿉니다. 한국어를 고르면 왼쪽 메뉴와 설명은 한국어로 바뀌고, 화면 제목(Overview, Inventory 등)은 영어로 남습니다. 이 가이드는 화면 제목 이름으로 메뉴를 적습니다.

<div class="sade-slides" markdown>

<div class="sade-slide" markdown data-title="Overview">

[![Overview](../../assets/screens/overview.png){ loading=lazy }](../../assets/screens/overview.png)

<small>자산 수, 상위 5개 API, 우선순위 분포, 접근 범위, 민감정보 유형 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Inventory">

[![Inventory](../../assets/screens/inventory.png){ loading=lazy }](../../assets/screens/inventory.png)

<small>상태별 칸, 늘 나오는 필터, 전체 API 목록 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="API 상세">

[![API 상세](../../assets/screens/api-overview.png){ loading=lazy }](../../assets/screens/api-overview.png)

<small>요약, 필드, 우선순위 근거 탭 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Flows">

[![Flows](../../assets/screens/flows.png){ loading=lazy }](../../assets/screens/flows.png)

<small>클라이언트, 서비스, DB, 외부 목적지 연결 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Log Sources">

[![Log Sources](../../assets/screens/logs.png){ loading=lazy }](../../assets/screens/logs.png)

<small>연결된 로그 소스 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Specifications">

[![Specifications](../../assets/screens/specs.png){ loading=lazy }](../../assets/screens/specs.png)

<small>등록한 명세와 코드에서 만든 명세 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Source Code">

[![Source Code](../../assets/screens/code.png){ loading=lazy }](../../assets/screens/code.png)

<small>GitHub 저장소 스캔과 스캔 결과 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Data Types">

[![Data Types](../../assets/screens/datatypes.png){ loading=lazy }](../../assets/screens/datatypes.png)

<small>민감정보 유형 19개, 탐지 규칙, 기업 규칙 추가 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Access Scope">

[![Access Scope](../../assets/screens/scope.png){ loading=lazy }](../../assets/screens/scope.png)

<small>내부, 협력사 대역과 주소 판정 테스트 (가상 데이터, 이전 화면)</small>

</div>

<div class="sade-slide" markdown data-title="Assessment">

[![Assessment](../../assets/screens/assessments.png){ loading=lazy }](../../assets/screens/assessments.png)

<small>점검 판정 결과 (가상 데이터, 이전 화면. 지금은 안내서 점검 89개를 보여 줍니다)</small>

</div>

</div>

| 메뉴 (한국어 화면) | 화면 | 기능 |
|---|---|---|
| Overview (개요) | [Overview](../features/overview.md) | API 자산, 우선순위 P1 + P2, 외부 접근, 민감정보, Shadow, Zombie API 수. 관리 우선순위 상위 API 5개, 우선순위 분포, 접근 범위, 민감정보 유형, Assessments Score |
| Connect (연동) | [Specifications](../connect/specs.md) (API 명세) | OpenAPI 명세 등록, 코드에서 만든 명세, 명세와 코드 차이 |
| | [Source Code](../connect/code.md) (소스 코드) | GitHub 저장소 스캔, 로컬 코드 올리기(zip, 폴더), 스캔 옵션, 설정 저장소, 스캔 결과, 게이트웨이 경로 |
| | [Log Sources](../connect/logs.md) (로그 소스) | [로그 파일 업로드](../connect/logs-csv.md), [syslog 수신](../connect/logs-syslog.md), [Kafka 구독](../connect/logs-kafka.md), 연결된 소스 관리 |
| APIs (API 자산) | [Inventory](../features/inventory.md) (인벤토리) | 전체 API 목록, Shadow, Zombie 칸, 필터, 엑셀 내려받기. 같은 서비스로 보이는 이름 합치기 제안 |
| | [Flows](../features/flows.md) (호출 흐름) | 서비스 맵(서비스, DB, 외부 목적지 연결 지도), API별 흐름(API 하나의 영향 범위). [서비스 이름](../policy/access-scope.md#settings) 합치기 |
| Rules (규칙) | [Data Types](../policy/data-types.md) (데이터 유형) | 민감정보 유형 19개, 탐지 규칙(정확히 일치 포함), 유형별 영향도 바꾸기, 기업 규칙 추가 |
| | [Access Scope](../policy/access-scope.md) (접근 범위) | 내부, 협력사 주소 대역, 주소 판정 테스트, Zombie 판정의 최소 관측 기간 |
| SADE AI | [Assessment](../features/assessments.md) (보안 점검) | 「기업 API 보안 관리 안내서」 점검 89개. 14개는 SADE가 수집 자료로 판정, 점검마다 조치 요청서 복사 |
| | [Configuration](../features/assessments.md#config) (설정) | 회사 상황, 인프라 문서, Slack 알림 연동, 채팅에 쓸 모델 연결 |

Inventory에서 API를 누르면 목록 위 패널에 [API 상세](../features/api-details.md)가 열리고, 전체 화면을 누르면 한 화면으로 봅니다.

모든 화면 오른쪽 아래 SADE 로고 버튼은 [SADE AI 채팅](../features/assessments.md#chat)을 엽니다. 채팅은 화면 오른쪽에 붙고, 본문은 그만큼 비켜 줍니다.

## 공통 표시

- 화면 사진은 개발용 가짜 API로 띄운 화면입니다. 서비스, 주소, 숫자는 모두 가상 값입니다.
- 출처 `Code`, `Spec`, `Log`: API나 필드를 확인한 입력입니다. 한국어 화면의 Inventory에서는 `코드`, `Spec`, `로그`로 나옵니다.
- 분석 실행(run): 화면의 숫자는 마지막으로 끝난 분석 결과입니다. 입력이 바뀌면 화면 위에 안내가 나오고, 분석이 끝나면 새 결과 보기 버튼이 나옵니다. 누른 뒤 Inventory와 Flows가 바뀝니다.
- 미확인, 미평가: 근거가 없는 항목에 붙습니다. 안전하다는 뜻이 아닙니다.
