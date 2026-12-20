# 문제 해결

## 설치

??? question "`port is already allocated`"

    8443, 6514, 1514 중 하나를 다른 프로그램이 씁니다. `.env`의 `SADE_HTTPS_PORT`, `SADE_SYSLOG_PORT`, `SADE_SYSLOG_PLAIN_PORT`를 바꿉니다.

    `./sade.sh`로 처음 설치하면 다음 빈 포트를 골라 `.env`에 적고 알려 줍니다. 이미 있는 `.env`의 포트가 막혀 있으면 멈추고 어느 포트인지 알려 줍니다.

??? question "`Set SADE_SECRET_KEY in .env`로 시작하지 않음"

    `.env`의 `SADE_SECRET_KEY`가 비었습니다. `./sade.sh`(Windows는 `.\sade.cmd`)로 시작하면 키를 만들어 넣습니다.

    직접 만들 때는 `openssl rand -base64 32 | tr '+/' '-_'`의 결과(44자)를 넣습니다.

??? question "예전 설치 데이터가 있다며 멈춤"

    같은 이름의 Docker 볼륨에 예전 설치의 데이터가 있고, 지금 `.env`는 새로 만든 것입니다. DB 비밀번호가 맞지 않아 멈춥니다. 셋 중 하나를 고르고 다시 실행합니다.

    - 예전 데이터를 계속 씀: 예전 설치 폴더의 `.env`를 이 폴더에 복사합니다.
    - 예전 데이터를 두고 새로 시작: 화면에 나온 대로 `.env`에 다른 `COMPOSE_PROJECT_NAME`을 적습니다.
    - 예전 데이터를 지움: 화면에 나온 `docker compose -p <이름> down -v`를 실행합니다. 되돌릴 수 없습니다.

??? question "화면은 뜨는데 오류가 남"

    `docker compose ps`에서 `migrate` 상태를 보고, `docker compose logs migrate backend`를 확인합니다.

??? question "다른 PC에서 대시보드가 안 열림"

    `SADE_HTTPS_BIND`가 `127.0.0.1`입니다. 열 주소로 바꾸고 방화벽으로 접속 주소를 제한합니다. 대시보드에는 로그인이 없습니다.

??? question "비밀번호를 바꾼 뒤 DB 접속 실패"

    비밀번호는 데이터 볼륨과 짝입니다. 처음 값으로 되돌립니다.

??? question "브라우저 인증서 경고"

    자체 서명 인증서입니다. 기업 인증서를 `nginx-certs` 볼륨에 `tls.crt`, `tls.key`로 넣습니다.

## 코드와 명세

??? question "GitHub 연결 저장이나 AI 키 저장이 실패함"

    `SADE_SECRET_KEY`의 형식이 틀렸습니다. 44자 키를 넣고 다시 시작합니다.

    키를 바꿨다면 예전 키로 저장한 토큰은 읽을 수 없습니다. 예전 키로 되돌리거나 토큰을 다시 저장합니다.

??? question "Source Code 화면이 토큰을 요구함"

    `.env`에 `SADE_CODE_SCAN_API_TOKEN`이 있습니다. 그 값을 화면에 넣으면 1시간 동안 열립니다. CI에서는 같은 값을 Bearer 토큰으로 보냅니다.

??? question "공개 저장소 스캔이 중간에 실패함"

    토큰 없는 GitHub.com API 요청은 IP마다 시간당 60회로 제한됩니다. 기본은 커밋 압축 파일 하나로 받지만, `SADE_SCAN_ARCHIVE=0`이거나 압축 파일을 쓸 수 없으면 파일을 하나씩 읽어 이 한도에 걸리기 쉽습니다. 읽기 전용 토큰을 넣습니다.

??? question "API가 하나도 나오지 않음"

    [지원하는 언어와 프레임워크](../reference/limitations.md)인지 확인합니다. Source Code 스캔 결과의 이슈와 미확인 Handler를 봅니다.

??? question "일부 파일을 읽지 못함"

    스캔 결과의 "읽지 못한 파일"에 나온 파일입니다. 읽기 한도를 넘었거나, Git LFS에 있거나, UTF-8이 아닌 파일입니다. 이 파일의 API는 결과에서 빠집니다.

    한도는 `.env`의 `SADE_SCAN_MAX_FILES`(20000개), `SADE_SCAN_MAX_BYTES`(읽은 파일 합계 100 MB), `SADE_SCAN_MAX_ARCHIVE_BYTES`(압축 파일 1 GB)로 바꿉니다.

??? question "코드 업로드 거절"

    zip 파일 하나나 폴더 하나를 올립니다. 크기는 500 MB 이하여야 합니다.

??? question "같은 서비스가 두 개로 보임"

    코드, 명세, 로그의 서비스 이름이 다릅니다. 명세는 코드와 같은 이름으로 올리고, 나머지는 [서비스 이름](../policy/access-scope.md#settings)에서 합칩니다.

??? question "명세 업로드 거절"

    OpenAPI 3.0, 3.1 JSON, 2 MiB 이하, 외부 `$ref` 없는 한 파일이어야 합니다. YAML과 Swagger 2.0은 받지 않습니다.

??? question "URL에서 가져오기 거절"

    - 폴더 주소가 `.env`의 `SADE_SPEC_FETCH_ALLOWED_DIRECTORIES`(내부망)나 `SADE_SPEC_FETCH_ALLOWED_PUBLIC_DIRECTORIES`(공개, HTTPS)에 정확히 있어야 합니다. 주소는 `/`로 끝납니다.
    - 내부망 주소는 backend 컨테이너에서 사설 IP로, 공개 주소는 공인 IP로 풀려야 합니다.
    - 그 주소가 JSON 파일 링크 목록을 보여 줘야 합니다. 한 번에 20개까지 가져옵니다.
    - 로그인을 요구하거나 다른 주소로 넘기는 곳에서는 가져오지 않습니다.

## 로그

??? question "로그를 넣었는데 Inventory가 그대로임"

    syslog와 Kafka 로그는 저장만 하고 분석하지 않은 상태입니다. Log Sources 로그 분석의 다시 분석을 누릅니다. 로그 파일은 완료 단계의 분석 시작을 누릅니다.

??? question "API에 들어가지 않은 줄이 많음"

    `service.name`과 `host.name`이 둘 다 없습니다. 로그 파일은 파일별 고정 서비스 이름, Kafka는 토픽별 서비스 이름, 그 밖에는 서버나 IP 이름 규칙을 넣습니다.

??? question "시각이 9시간 밀림"

    시간대 없는 UTC 시각입니다. syslog, Kafka는 소스 시간대를 UTC로 바꾸고, 로그 파일은 `.env`의 `SADE_LOG_TIMEZONE`을 `UTC`로 바꿉니다.

??? question "Kafka에서 브로커 이름을 찾지 못함"

    이름이 서버의 `/etc/hosts`에만 있습니다. `.env`의 `SADE_EXTRA_HOSTS`에 넣고 다시 시작합니다.

??? question "syslog TLS 연결 실패"

    `SADE_SYSLOG_HOST`가 `localhost`입니다. 실제 이름이나 IP로 바꾸고 `docker compose up -d`, `docker compose restart vector`를 실행한 뒤 새 인증서를 보내는 서버에 다시 넣습니다.

??? question "로그 소스가 \"확인 필요\""

    Vector가 멈췄거나, Kafka가 응답하지 않거나, Kafka 메시지가 5분 넘게 쌓여만 있거나, syslog가 1시간 넘게 들어오지 않았습니다. 화면에 나온 이유를 확인합니다.

??? question "큰 로그 파일이 올라가지 않음"

    파일 하나의 기본 한도는 200 MiB입니다. `.env`의 `SADE_MAX_UPLOAD_BYTES`로 늘립니다. 한 번에 5개까지 올립니다.

## 우선순위와 상태

??? question "미평가(—) API가 많음"

    판단할 근거가 모자랍니다. API 상세의 우선순위 근거에서 확인하지 못한 것과 필요한 자료를 보고 채웁니다.

    채우는 방법은 [관리 우선순위](../features/priority.md#evidence)에 있습니다.

??? question "예전 분석의 등급 기준이 다름"

    분석 결과는 만든 때의 우선순위 규칙을 그대로 둡니다. 다시 분석하면 지금 규칙(P1~P5)으로 다시 매깁니다.

??? question "Zombie가 나오지 않음"

    호출 0건 Zombie는 그 서비스의 로그가 있어야 판정합니다. Access Scope의 Zombie 판정에 최소 관측 기간을 정했다면, 서비스 로그의 첫 시각과 마지막 시각 사이가 그보다 짧을 때 상태를 비워 둡니다. 로그를 더 모으거나 기간을 줄입니다.

??? question "Shadow로 볼 줄 알았는데 비어 있음"

    로그에서만 보인 경로는 2xx 응답을 받은 호출이 있어야 Shadow입니다. 404, 405 응답만 있으면 상태를 비워 둡니다.

## 알림

??? question "Slack 알림이 오지 않음"

    - 새로 P1이 된 API만 보냅니다. 이전 분석부터 P1이던 API, 알림을 끈 동안의 분석은 보내지 않습니다.
    - API 담당자가 지정되고, 담당자 매핑 JSON에 그 담당자가 있어야 합니다. 담당자를 먼저 정하고 분석합니다.
    - 설정 저장만으로는 메시지를 보내지 않습니다.
