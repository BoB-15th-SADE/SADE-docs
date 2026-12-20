# 문서 기준

이 가이드는 공개 저장소 [BoB-15th-SADE/sade-api](https://github.com/BoB-15th-SADE/sade-api)의 `main` 브랜치 `f3f84b4` (2026-12-17)를 기준으로 작성했습니다. 모든 페이지의 설명을 이 커밋의 코드와 대조했습니다.

이전 문서는 비공개 개발 저장소의 `df6e0cc` (2026-11-25)와 그보다 앞선 커밋을 기준으로 했습니다. 그 뒤로 아래가 크게 바뀌었습니다.

- 관리 우선순위: P1~P4 신호 방식에서 P1~P5 사다리 규칙(v5)으로 바뀌었습니다. P1은 로그로 실제 전달이 확인된 경우입니다.
- 보안 점검: 기준이 「기업 API 보안 관리 안내서」(2026-12-17판)로 바뀌었습니다. 점검 89개 중 14개를 SADE가 판정하고, 점검마다 여러 API를 묶은 조치 요청서를 복사합니다.
- 상태: 명세에 없는데 호출되는 Shadow API와 호출이 없거나 폐기 예정인 Zombie API를 표시합니다. Zombie 최소 관측 기간을 정할 수 있습니다.
- 알림: 새로 P1이 된 API를 담당자에게 Slack DM으로 알립니다.
- 코드 스캔: Spring Boot(Java, Kotlin) 말고도 Express, NestJS, Fastify, Next.js, PHP, FastAPI, Rust(외부 호출)를 읽습니다. DB 접근 방식과 개인정보 흐름 추적이 넓어졌고, zip과 폴더 업로드가 더해졌습니다.
- 로그: CSV 말고 로그 파일(JSON 줄, nginx, Apache, Caddy)도 올립니다. 필수 칸에 상태 코드가 더해졌습니다.
- Data Types: 유형별 영향도를 바꾸고, 정확히 일치하는 이름만 잡는 규칙을 만들 수 있습니다.

## 화면 사진

화면 사진은 이번에 다시 찍지 않았습니다. 사진은 2026-11-25 이전 화면이라 메뉴 이름, 카드, 열 구성이 지금 화면과 다를 수 있습니다. 설명이 사진과 다르면 설명을 따르세요.

## 확인한 코드

| 문서 영역 | 확인한 곳 |
|---|---|
| 메뉴, 화면 | `apps/frontend/src/layout/nav.ts`, `App.tsx`, `pages/`, `i18n/ko*.json` |
| 관리 우선순위 | `docs/contracts/api_priority_v5.md`, `apps/analysis-worker/src/sade_analysis_worker/mapping/priority_v5.py`, `apps/backend/src/sade_backend/services/results.py`, `inventory_priority.py` |
| 보안 점검 | `apps/backend/src/sade_backend/data/framework_checks.json`, `services/framework_checks.py`, `apps/frontend/src/pages/assessments/` |
| 알림 | `apps/backend/src/sade_backend/services/notifications/`, `libs/sade-common/src/sade_common/notification_events.py` |
| SADE AI 채팅 | `services/ai_chat.py`, `services/ai_models.py` |
| 코드 연동과 코드 스캔 | `apps/backend/src/sade_backend/code_sources.py`, `apps/code-worker/src/sade_code_worker/` |
| 명세 연동 | `code_sources.py`의 명세 등록, `services/spec_fetch.py` |
| 로그 연동과 처리 | `apps/backend/src/sade_backend/api/logs.py`, `services/log_mapping.py`, `services/stream_source.py`, `deploy/vector/`, `apps/analysis-worker/src/sade_analysis_worker/` |
| 민감정보 | `libs/sade-common/src/sade_common/sensitive/` |
| 설치, 구성 | `sade.sh`, `sade.ps1`, `sade.cmd`, `compose*.yaml`, `.env.example`, 저장소 README |

설명 문서와 실행 코드가 다르면 코드의 메뉴, 한도, 동작을 따랐습니다.

## 유지보수 기준

- 기능이 바뀌면 같은 경로의 한국어, 영어 파일을 함께 고칩니다. `tools/verify_docs.py`가 두 언어의 파일 목록과 링크를 확인합니다.
- 지금 영어 페이지는 한국어 페이지 안내만 담고 있습니다.
- 공개 사이트이므로 실제 기업 이름, 내부 주소, 토큰, 실제 로그를 넣지 않습니다. 예시는 가상 값만 씁니다.
