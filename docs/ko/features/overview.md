# Overview

Overview는 마지막으로 끝난 분석 결과를 요약합니다.

화면 오른쪽 위의 "최근 분석 완료"는 선택한 분석이 끝난 시각입니다. 실시간 수집 시각이나 화면 새로고침 시각과 다릅니다.

[![Overview 화면](../../assets/screens/overview.png){ loading=lazy }](../../assets/screens/overview.png)
<small>예시 화면 (가상 데이터)</small>

## 화면 구성

위에서 아래 순서입니다.

| 영역 | 내용 | 누르면 |
|---|---|---|
| API 자산 | 전체 API 수. 기타 관측이 있으면 "기타 관측 n" 링크가 함께 나옵니다 | Inventory |
| 우선순위 P1 + P2 | P1, P2 API 수 | P1, P2로 거른 Inventory |
| 외부 접근 API | 접근 범위가 외부 노출(Public)이나 협력사(Partner)로 확정된 API 수 | 그 범위로 거른 Inventory |
| Sensitive API | 민감 유형이 있는 API 수 | 민감 API로 거른 Inventory |
| Shadow API | Shadow 상태인 API 수 | Shadow로 거른 Inventory |
| Zombie API | Zombie 상태인 API 수 | Zombie로 거른 Inventory |
| 관리 우선순위 상위 API 5개 | 등급이 정해진 API 중 우선순위가 가장 높은 5개. 열은 API, 서비스, 관리 우선순위, 근거입니다 | API 이름은 API 상세, 서비스는 그 서비스로 거른 Inventory. "인벤토리 보기"는 Inventory |
| 우선순위 분포 | P1~P5와 미평가 API 수 | 그 등급으로 거른 Inventory |
| 접근 범위 | API마다 확정한 접근 범위(외부 노출, 협력사, 내부, 알 수 없음)별 API 수 | 그 범위로 거른 Inventory |
| 민감정보 유형 | 민감 유형별 API 수. 많은 순으로 5개까지 | 그 유형으로 거른 Inventory |
| Assessments Score | [점검](assessments.md#rules)에서 SADE가 판정한 점검(취약, 양호) 중 양호의 비율 | |

- API 자산, 우선순위 P1 + P2, Sensitive API 카드 아래 추이는 완료된 분석이 두 번 이상 쌓인 뒤에 나옵니다.
- 상위 5개의 근거 칸에는 맞은 등급 조건 2개까지와, 민감 유형, "DB 쓰기", "응답에서 민감정보 확인" 중 3개까지, 출처(코드, Spec, 로그)가 나옵니다.
- 상위 5개에는 등급이 정해진 API만 나옵니다. 미평가 API는 Inventory에서 봅니다.
- 한 API에 민감 유형이 여러 개면 민감정보 유형 카드에서 겹쳐 셉니다. 실제 값 전송을 확인한 수가 아닙니다.
- Assessments Score 아래에는 "판정 n개 중 양호 n개"가 나옵니다. 증적 부족, 점검, 해당 없음은 점수에서 빼고 "제외 항목" 수로 보여 줍니다.

!!! note "외부 접근 API의 추정 값"
    외부 접근 API는 확정된 접근 범위만 셉니다. 확정하려면 환경 이름이 있는 접근 로그나 해석된 게이트웨이 경로 규칙이 필요합니다.

    로그의 클라이언트 IP, 게이트웨이 경로, 명세의 서버 주소로 외부 접근이 짐작되지만 아직 확정하지 못한 API가 있으면 카드에 "추정 n개, 확정 전"이 함께 나옵니다. 자세한 기준은 [접근 범위](../policy/access-scope.md)를 봅니다.

- 오른쪽 아래 SADE 버튼은 [SADE AI 채팅](assessments.md#chat)을 엽니다. 모든 화면에 있습니다.

검토를 시작할 때는 P1, P2 API의 [API 상세](api-details.md) 우선순위 근거 탭에서 판정 근거를 확인합니다.
