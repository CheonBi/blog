---
title: 'CI 이미지가 개발서버의 앱이 되기까지'
tags:
  - github-actions
  - docker
  - ci-cd
  - deployment
published: false
date: 2026-10-16
description: GitHub Actions의 빌드부터 사내 레지스트리, self-hosted runner, 개발서버 설정과 배포까지 이어지는 경로를 기록한다.
---

## Table Of Contents

## 이미지가 만들어진 뒤에도 배포는 남아 있다

`develop`에 코드를 push하면 GitHub가 프론트와 서버를 빌드하고 테스트한다. 통과한 jar는 사내 NAS 레지스트리의 Docker 이미지에 들어간다. 개발서버에 설치한 self-hosted runner가 그 이미지를 받아 앱 컨테이너를 다시 띄운다. 이때 앱 설정값의 원본은 이미지가 아니라 개발서버의 `.env.dev`다.

이 글은 **2026년 10월 16일** 기준 로컬 `develop`과 작업 브랜치의 커밋 기록, 구성 파일을 fetch 없이 확인한 내용이다. 러너 설치 상태와 GitHub API 결과는 앞선 서버 점검 기록에 근거한다. 글을 쓰면서 서버에 다시 접속하거나 현재 상태를 재조회하지 않았다.

```text
develop push
    ↓
GitHub Actions / build (ubuntu-latest)
    checkout → JDK 17 → ./gradlew clean build (테스트와 jar 생성)
    Dockerfile.gh → /app/app.jar + /deploy/{compose, 스크립트, env 견본}
    사내 NAS 레지스트리 → <app>:dev-latest, <app>:dev-<commit-id>
    ↓
GitHub Actions / deploy-dev (self-hosted, <runner-name>, 개발서버)
    ~/service/<app>/deployment/deploy-dev.sh
    .env.dev의 APP_IMAGE로 pull → /deploy 추출 → env 검사 → compose up -d
    ↓
app 컨테이너 (dev 프로필, 외부 개발 DB)

main push: build 뒤 <app>:latest, <app>:<commit-id> 저장. 운영·폐쇄망 배포는 수동
PR: build·test만 실행. 이미지 push와 개발서버 배포는 없음
```

## 1. PR, push, 수동 실행은 어디까지 가는가

`main.yml`은 `main`·`develop`의 push와 PR, 수동 실행(`workflow_dispatch`)을 받는다. `build`는 GitHub의 `ubuntu-latest`에서 checkout하고 Temurin JDK 17로 `./gradlew clean build`를 실행한다. PR은 여기까지다. 테스트에 실패하면 서버 테스트 HTML 보고서를 artifact로 올린다. 수동 실행에서는 `main`·`develop`에서만 이미지를 push한다. 같은 ref의 PR에 새 실행이 오면 앞선 실행을 취소하지만, 일반 push는 취소하지 않도록 `concurrency`를 두었다.

루트 `build.gradle`의 `build.finalizedBy exportArtifacts`는 서버 `bootJar`를 Docker 빌드가 사용할 위치로 복사한다. 서버 빌드는 프론트 `dist`를 서버의 `public` 리소스로 옮겨 jar에 넣고 JUnit Platform 테스트를 실행한다. 따라서 CI의 Gradle 단계가 프론트·서버 빌드와 테스트를 맡는다. `Dockerfile.gh`는 이미 만들어진 jar를 복사한다. 로컬용 `Dockerfile`은 이미지 안에서 Gradle을 실행하는 멀티스테이지 빌드이며 `-x test`를 쓴다.

서버 테스트에는 PostgreSQL 17 Testcontainers를 사용하는 DB 통합 테스트가 있다. Flyway 마이그레이션과 앱 기동을 공용 개발 DB에 닿기 전에 검사하려는 목적이다. 실패·생략한 테스트는 로그에 표시하고, 단위·DB 마이그레이션·앱 기동·매퍼·API 등으로 묶은 결과를 콘솔과 `GITHUB_STEP_SUMMARY`에 남긴다. Docker가 없는 로컬 환경에서는 DB 테스트가 생략될 수 있지만, CI에서는 생략을 실패로 다루는 테스트 코드도 있다.

빌드가 통과하면 `main`에는 `<app>:latest`와 `<app>:<commit-id>`, `develop`에는 `<app>:dev-latest`와 `<app>:dev-<commit-id>`를 붙인다. `latest` 계열은 다음 push 때 가리키는 이미지가 바뀌고, 커밋 식별자를 넣은 태그는 특정 소스 버전을 가리킨다. `main`은 운영·폐쇄망용 이미지를 만들지만 이 워크플로에서 자동 배포하지 않는다. `main` push의 `main-drift` job은 `develop`에 아직 반영되지 않은 파일 변경을 Actions 경고와 Summary로 남긴다.

`deploy-dev`는 `needs: build`라 빌드 성공 뒤에만 시작한다. `develop` push와 그 브랜치의 수동 실행에서 `runs-on: [self-hosted, <runner-name>]`으로 개발서버에 배정한다. `environment: dev`는 GitHub Deployments에 실행과 앱 링크를 남기고, `concurrency: deploy-dev`는 배포가 겹치지 않게 한다. `notify`는 `main`·`develop` push의 빌드·배포 결과를 Discord로 보낸다. 웹훅이 없거나 전송에 실패해도 본 작업의 결과는 바뀌지 않는다. **Deployments에는 CI 배포만 기록된다.** 서버에서 직접 실행한 배포와 롤백은 자동 반영되지 않는다.

## 2. 앱과 배포 파일을 한 이미지에 넣은 이유

이미지에는 실행할 앱과 서버에서 꺼내 쓸 배포 파일이 따로 들어 있다.

```text
Docker 이미지
  /app/app.jar       실행할 앱
  /deploy/           서버 배포 폴더로 추출할 파일
    deploy-dev.sh, _common.sh, docker-compose.dev.yml, .env.dev.example, ...
```

`/deploy`의 스크립트는 앱 컨테이너 안에서 실행되지 않는다. 서버의 `deploy-dev.sh`가 `_common.sh`의 `copy_from_deploy`를 사용해 임시 컨테이너를 `docker create`로 만들고, `docker cp`로 파일을 꺼낸 뒤 임시 컨테이너를 지운다. `sync_deploy_files`는 이미지에 실린 **새 `deploy-dev.sh`의 `DEPLOY_FILES` 목록**만 갱신하고 새 스크립트로 `exec`한다. 개발 배포의 목록은 `_common.sh`, `deploy-dev.sh`, `docker-compose.dev.yml`, `.env.dev.example` 네 파일이다. 앱 이미지와 그 버전의 compose·스크립트를 맞추는 절차다.

첫 배포 때는 서버에 스크립트가 없으므로 이미지를 pull해 `/deploy`를 먼저 추출한다. 이후 서버의 `~/service/<app>/deployment/`에서 `deploy-dev.sh`를 실행한다. 스크립트는 `.env.dev`의 `APP_IMAGE`를 pull하고 배포 파일을 갱신한다. env·compose·이미지 참조를 검사하고 외부 네트워크와 볼륨을 준비한 뒤 `compose pull`을 한다. 이미지가 바뀌었다면 배포 파일도 다시 동기화한다. 마지막으로 `compose up -d`를 실행하고 `localhost:${APP_PORT}/`에서 HTTP 200이 나오는지 **최대 180초** 확인한 후 성공 이력을 남긴다. 두 번 이상 재시작하거나 시간 안에 200이 없으면 실패로 끝내고 로그를 보여 준다.

`.dockerignore`의 허용 목록은 `/deploy`에 서버용 스크립트·compose·견본·README만 들어가게 한다. 실제 `.env.dev`, 배포 이력, 백업, 번들, override, 로컬 전용 파일은 제외한다. 여기서 env 견본은 `.env.dev.example` 같은 **비밀값 없는 템플릿**이다. `DB_PASSWORD=CHANGE_ME`는 자리표시자이며 실제 비밀번호를 담은 `.env.dev`가 아니다.

서버는 Git clone이나 별도 scp 없이 이미지와 서버별 `.env.<env>`로 배포할 수 있다. 운영 롤백은 대상 이미지에서 나온 compose와 견본으로 검증하고 컨테이너를 다시 만든다. 폐쇄망에는 앱과 배포 파일을 담은 이미지의 tar 번들 하나를 반입할 수 있다. 다만 **앱 이미지를 되돌려도 DB 스키마는 되돌아가지 않는다.** Flyway 변경을 되돌려야 한다면 DB 복원도 따로 판단해야 한다. 서버별 조정은 다음 배포에 교체될 배포 파일을 직접 수정하는 대신 별도 override 파일에 둔다.

## 3. `.env.dev`의 값이 앱에 닿는 경로

실제 설정값은 개발서버의 `~/service/<app>/deployment/.env.dev`에 있다. 처음 `/deploy`를 추출한 뒤 서버에서 `cp .env.dev.example .env.dev`를 실행하고 `CHANGE_ME`를 실제 값으로 채운다. CI가 checkout한 소스에는 gitignore 대상인 실제 `.env`가 없다. `Dockerfile.gh`는 jar와 허용된 `deployment/`만 복사한다. `.dockerignore`의 `deployment/*`는 실제 `.env.dev`를 제외하고, `**/.env`는 어느 경로의 `.env`든 제외한다. 서버 `build.gradle`의 `localOnlyFiles`도 jar·war에서 `**/.env`와 `**/application-local.properties`를 뺀다. 로컬 설정이 이미지에 섞이지 않게 하는 경계다.

```text
개발서버 .env.dev
  APP_IMAGE → deploy-dev.sh의 docker pull, compose의 app image
  APP_NAME, APP_PORT, DB_* → docker compose --env-file .env.dev의 값 치환
                              + docker-compose.dev.yml의 env_file: .env.dev
                                → 앱 컨테이너 환경변수
                                  → Spring application.properties의 ${DB_HOST}, ${DB_PASSWORD} ...
```

`docker compose --env-file`은 `${APP_IMAGE}`·`${APP_PORT}`처럼 **compose 파일 안의 값**을 치환한다. 서비스의 `env_file:`은 `.env.dev`의 키를 **앱 컨테이너 환경변수**로 전달한다. `environment:`에 지정한 `SPRING_PROFILES_ACTIVE=dev` 같은 고정값은 같은 키가 있으면 `env_file`보다 우선한다. Spring의 `application.properties`는 `${DB_HOST}`·`${DB_PASSWORD}`를 컨테이너 환경에서 읽는다. `spring.config.import=optional:classpath:.env[.properties]`는 로컬 개발용이다. 배포 jar에서 `.env`를 제외하므로 배포 시 값 공급 경로가 아니다.

새 이미지의 `/deploy/.env.dev.example`은 **검사 기준**도 된다. `require_example_keys`는 견본에서 `CHANGE_ME`가 들어간 키를 필수로 보고, compose가 최종적으로 앱에 전달할 값이 비었거나 `CHANGE_ME`이면 중단한다. 나머지 견본 키가 없으면 경고한다. `require_app_image_from_env`는 compose의 실제 이미지가 `.env.dev`의 `APP_IMAGE`와 같은지 확인한다. 검사 전에 배포 파일은 이미 갱신됐을 수 있지만, 검사에서 멈추면 실행 중인 앱은 이전 버전 그대로다. 값을 고치고 같은 스크립트를 다시 실행하면 된다.

설정값만 바꿀 때는 서버의 `.env.dev`를 수정하고 재배포하거나 compose를 다시 올리면 된다. 이미지 재빌드는 필요 없다. 반면 compose·스크립트·견본이 바뀌면 새 이미지가 필요하다. GitHub Secrets에는 CI가 레지스트리에 로그인할 계정·비밀번호와 알림용 웹훅 주소만 둔다. 앱의 DB 설정값은 GitHub Secrets에서 주입하지 않는다.

## 4. 개발서버 runner는 어떻게 job을 받는가

GitHub 클라우드 VM에서 실행하는 `build`는 사내망 개발서버에 직접 닿지 못한다. 개발서버에 설치한 공식 [actions/runner](https://github.com/actions/runner)가 `deploy-dev` job을 받는다. 이 프로그램은 GitHub 호스팅과 self-hosted runner에 쓰이고 MIT 라이선스로 공개돼 있다. [GitHub 설명](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners#cloud-hosts-used-by-github-hosted-runners)에 따르면 Azure Pipelines Agent를 바탕으로 만들어졌다. 설치 폴더명은 사용자가 정할 수 있고, Kubernetes에서 runner 수를 조절하는 [Actions Runner Controller](https://docs.github.com/en/actions/reference/runners/self-hosted-runners#actions-runner-controller)는 별개다.

앞선 점검에서 러너 설정에는 작업 폴더 `_work`, V2 흐름 사용 여부, 연결할 저장소와 broker 주소가 기록돼 있었다. GitHub API에서는 필요한 self-hosted·Linux·X64 라벨과 배포용 라벨, `online` 상태를 확인했다. **이는 당시 관찰값이며 현재 상태를 다시 조회한 결과는 아니다.** `deploy-dev`에는 checkout 단계가 없어 `_work`에 이 job의 소스 checkout이 필요하지 않았다. 점검 당시에도 거의 비어 있었고, 배포 파일은 러너 계정 홈 아래 `~/service/<app>/deployment/`에 있었다.

`config.sh --url <저장소> --token <등록 토큰>`으로 러너를 한 번 등록한다. 등록 토큰은 한 시간 유효한 일회용 값이다. 러너는 RSA 키 쌍을 만들고 공개키를 등록한다. 비밀키는 로컬 `.credentials_rsaparams`에, 접속 설정은 `.runner`와 `.credentials`에 남는다. Listener는 비밀키로 서명해 짧은 수명의 접근 토큰을 받고, GitHub로 **나가는 연결**을 열어 job을 기다린다. `.credentials*`가 유출되면 다른 곳에서 러너로 위장해 job을 받을 위험이 있다. 자세한 흐름은 [runner 인증 설계](https://github.com/actions/runner/blob/main/docs/design/auth.md)에 있다.

`build`가 성공하면 GitHub는 `runs-on`에 적힌 라벨을 모두 가진 온라인·유휴 러너를 찾는다. `environment: dev`와 `concurrency: deploy-dev`는 GitHub 쪽의 배포 기록과 실행 순서에 관여한다. 맞는 러너가 없으면 job은 대기한다. Listener가 job을 받으면 `Runner.Worker`를 띄우고, Worker가 `run:`의 배포 스크립트를 **러너 계정의 bash와 권한**으로 실행한다. 결과와 로그를 보내고 job이 끝나면 Worker가 종료된다. Linux에서는 `svc.sh install`로 systemd 서비스에 등록해 재부팅 뒤 다시 연결할 수 있다. 러너 소프트웨어는 기본적으로 자동 업데이트된다.

워크플로를 수정할 수 있는 사람이 해당 라벨의 job을 추가하면 개발서버에서 그 명령이 실행된다. 점검 당시에는 팀 내부 private 저장소였지만 public 전환이나 fork PR 허용 시 러너 접근 정책을 다시 봐야 한다. 러너 계정에는 `docker pull`·`docker compose` 권한이 필요하다. 서비스가 멈추거나 설치 폴더가 없어지면 `deploy-dev`는 러너를 기다린다. 저장소의 **Settings → Actions → Runners**, 서버의 `.runner` 설정, systemd 서비스와 Listener 프로세스를 확인하면 된다. 배포 중에는 Worker도 보인다. 인증 파일 내용은 출력하거나 공유하지 않는다.

### 서버에서 GitHub로 연결한다

러너 통신은 개발서버에서 GitHub로 나가는 **HTTPS 443**으로 시작한다. GitHub가 개발서버에 새 인바운드 연결을 열 필요는 없다. [`BrokerHttpClient.cs`](https://github.com/actions/runner/blob/main/src/Sdk/WebApi/WebApi/BrokerHttpClient.cs)의 broker 경로에는 세션 생성 `POST /session`, 삭제 `DELETE /session`, job 수신 `GET /message?sessionId=...&status=...&runnerVersion=...`, 수신 확인 `POST /acknowledge`가 있다. 요청에는 JSON 본문과 `Authorization: Bearer` 인증이 쓰인다. `/message` 요청을 기다리는 방식이 long polling이다.

실시간 로그는 job 정보에 `FeedStreamUrl`이 있으면 [`JobServer.cs`](https://github.com/actions/runner/blob/main/src/Runner.Common/JobServer.cs)가 `wss://` WebSocket을 시도한다. 주소가 없거나 연결할 수 없으면 HTTPS REST 경로를 쓴다. WebSocket도 처음에는 443의 HTTP 업그레이드로 시작한다. [`BrokerServer.cs`](https://github.com/actions/runner/blob/main/src/Runner.Common/BrokerServer.cs)의 broker WebSocket 코드는 주석상 임시 연결 시험(`Temporary probe`)이며, 여기서 확인한 job 수신 경로는 여전히 `GET /message`다. **job 대기와 로그 전송은 서로 다른 경로**다.

방화벽에서는 [GitHub의 러너 통신 요구사항](https://docs.github.com/en/actions/reference/runners/self-hosted-runners#communication)에 따라 `github.com`, `api.github.com`, `*.actions.githubusercontent.com` 등 기능별 도메인으로 나가는 443을 허용해야 한다. `deploy-dev.sh`의 `docker pull`은 별개의 통신이므로, 개발서버에서 **사내 NAS 레지스트리로 나가는 연결**도 필요하다.

## 5. polling, long polling, SSE를 구분하기

세 방식은 서버가 응답을 언제 끝내는지가 다르다.

| 방식         | 서버의 응답                         | 새 일이 올 때까지                      |
| ------------ | ----------------------------------- | -------------------------------------- |
| polling      | 즉시 “없음”을 응답                  | 클라이언트가 정해진 간격 뒤 다시 요청  |
| long polling | 일이 생기거나 timeout일 때까지 보류 | 연결을 유지하고, timeout이면 다시 요청 |
| SSE          | `text/event-stream`을 열어 둠       | 같은 응답으로 여러 이벤트를 계속 전송  |

0초에 요청하고 12초에 job이 생겼다고 하자. 30초 간격 polling은 다음 요청인 30초에 job을 받아 **18초 늦는다**. long polling은 보류 중인 요청에 12초에 응답한다. timeout은 일이 없을 때 기다리는 상한이지 새 job을 그때까지 늦추는 간격이 아니다. 대신 서버는 대기 연결을 관리해야 한다. Spring으로 구현한다면 `DeferredResult` 같은 비동기 요청 처리로 대기 중인 스레드를 계속 점유하지 않게 설계할 수 있다.

같은 애플리케이션의 알람 전달에는 `SseEmitter`와 브라우저 `EventSource`를 쓴 SSE 구현도 있다. 브라우저는 재연결할 때 `Last-Event-ID`를 보내고, 연결이 닫힌 경우 이 구현은 쿼리의 `lastEventId`도 사용한다. **long polling은 한 요청에 한 응답이고, SSE는 한 연결로 여러 이벤트를 보낸다.**

**추정:** GitHub가 job 수신에 SSE 대신 long polling을 선택한 공식 이유는 확인하지 못했다. 한 러너가 한 번에 한 job을 처리하는 구조, 요청마다 상태·버전을 보내는 설계, 끝나지 않는 응답을 회사 프록시가 버퍼링하거나 차단할 가능성, Azure Pipelines Agent에서 이어진 구조가 배경일 수 있다. 이는 확인한 동작을 설명하기 위한 가설이며 GitHub의 공식 설계 근거가 아니다.

## 6. 커밋 기록에서 보인 설계 전환

다음 순서는 커밋 메시지와 변경 diff로 확인한 **문제 → 변경 → 효과**다. 공개 글에서는 내부 커밋 식별자와 브랜치 이름을 뺐다.

**이미지 생성과 서버 수동 배포.** 처음에는 `main` push에서 빌드·테스트 후 사내 NAS 레지스트리에 이미지를 올렸고, dev·prod·폐쇄망 스크립트와 compose를 따로 두었다. Docker 빌드 컨텍스트에서 `deployment/` 전체를 제외해 `Dockerfile.gh`에는 jar만 담겼다. 서버 배포 파일과 이미지가 서로 다른 버전으로 움직일 수 있었다. 이후 템플릿의 이미지 alias를 앱 전용 이름으로 바꾸었다.

**설정과 배포 파일을 이미지 버전에 맞춤.** 로컬 `.env`와 `application-local.properties`가 PC 빌드 산출물 또는 Docker 컨텍스트에 들어갈 가능성을 보고 jar·war 제외 규칙과 하위 경로 `.dockerignore`를 추가했다. compose에 환경변수 키를 하나씩 나열하던 방식은 `env_file`로 바꾸었다. 서버용 배포 파일을 이미지 `/deploy`에 넣고 pull 뒤 추출·재실행하며, 롤백 대상 이미지의 compose로 검증하게 했다. 로컬 공용 설정은 추적하고 개인 값은 `.env`로 옮겼다. Windows CRLF의 `\r`이 서버의 `APP_IMAGE`·`APP_NAME` 값에 붙어 배포를 망치는 문제도 막았다.

**개발서버 자동 배포를 연결함.** `develop` push와 PR을 CI 대상으로 추가하고, 앱 전용 이미지의 `main`·`dev-` 태그를 분리했다. `deploy-dev`를 self-hosted runner에서 실행하고 개발 배포에는 `DEPLOY_FILES`로 필요한 파일만 추출했다. `main-drift` 경고와 실패 테스트 보고서 업로드도 이때 들어왔다. 이미지 생산 뒤 개발서버의 실제 기동까지 워크플로가 이어졌다.

**배포 전 검증과 기록을 보강함.** 공용 개발 DB에 SQL을 적용하기 전에 PostgreSQL 17 Testcontainers 통합 테스트를 추가했다. 테스트 결과를 종류별로 콘솔과 Actions Summary에 남기고, 자동 배포를 GitHub `dev` 환경 이력에 기록했다. `main`·`develop` push 결과는 Discord로 알리되 알림 실패와 본 작업의 실패는 분리했다.

로컬 ref에서는 작업 브랜치의 마지막 커밋이 `develop`의 조상이고, 그 브랜치에만 남은 커밋은 없었다. `develop`에는 그 이후 배포 환경 기록과 알림 변경이 더 들어 있었다. **이 판정은 fetch하지 않은 로컬 ref 기준**이다.

## 7. 실패와 롤백에서 확인할 것

빌드가 실패하면 `build` 로그부터 본다. 테스트 실패라면 Actions Summary와 업로드된 HTML 보고서도 확인한다. 빌드는 성공했는데 배포가 시작하지 않으면 러너의 `online` 상태와 배포용 라벨, systemd 서비스, GitHub로 나가는 443을 확인한다. pull에 실패하면 사내 NAS 레지스트리로 나가는 경로와 로그인 상태를 본다. env 검사나 기동 확인에서 멈추면 서버의 `.env.dev`, 현재 이미지의 견본, compose 로그를 대조한다. 비밀값은 Actions 로그나 문서에 옮기지 않는다.

개발서버 버전을 되돌릴 때는 `.env.dev`의 `APP_IMAGE`를 `dev-<commit-id>` 태그로 바꾸고 `deploy-dev.sh`를 다시 실행할 수 있다. 그러면 앱 이미지와 개발 배포 파일을 같은 버전으로 맞춘다. 운영·폐쇄망의 `rollback.sh`는 대상 이미지의 compose를 사용하지만, 개발서버의 이 절차와 DB 복원 판단은 별개다. GitHub Deployments 기록에 없는 수동 조치가 있을 수 있으므로 서버에서 실제 실행 중인 컨테이너 이미지도 확인해야 한다.

## 다시 확인할 질문

1. `develop` PR과 push는 각각 어디까지 실행되고, `main` push는 어디까지 자동으로 진행되는가?
2. 이미지의 `/deploy/.env.dev.example`과 서버의 `.env.dev`는 각각 무엇을 맡는가?
3. `docker compose --env-file`과 서비스의 `env_file:` 중 어느 쪽이 `${APP_IMAGE}`를 치환하고, 어느 쪽이 `DB_PASSWORD`를 앱에 전달하는가?
4. 러너가 대기할 때 누가 연결을 시작하며, job 수신과 실시간 로그는 같은 경로를 쓰는가?
5. 앱 이미지를 되돌릴 때 compose 버전과 DB 마이그레이션은 각각 어떻게 확인해야 하는가?

## 더 읽을거리

- [GitHub Docs: Adding self-hosted runners](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/add-runners) · 등록 토큰, 설치와 상태 확인
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners) · 라벨 배정, 업데이트와 통신 요구사항
- [GitHub Docs: Configuring the runner as a service](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/configure-the-application) · `svc.sh`와 systemd
- [actions/runner: 인증 설계](https://github.com/actions/runner/blob/main/docs/design/auth.md) · RSA 키, 접근 토큰, Listener와 Worker
- [actions/runner: BrokerHttpClient.cs](https://github.com/actions/runner/blob/main/src/Sdk/WebApi/WebApi/BrokerHttpClient.cs) · [JobServer.cs](https://github.com/actions/runner/blob/main/src/Runner.Common/JobServer.cs) · [BrokerServer.cs](https://github.com/actions/runner/blob/main/src/Runner.Common/BrokerServer.cs) · job 수신과 로그 통신
