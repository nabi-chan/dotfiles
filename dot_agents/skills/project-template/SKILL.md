---
name: project-template
description: billing-notes 초기 설정에서 굳힌 구조·규칙·스택(pnpm·Turborepo·Biome·mise 모노레포, Hono Workers API와 푸시 릴레이, TanStack Start 웹, Swift·Skip Fuse 앱, 캔버스 기반 디자인 시스템, docs/fixed 결정 기록, orca 오케스트레이션)으로 새 모노레포 프로젝트를 시작하게 하는 스킬. 사용자가 "project-template", "billing-notes처럼 새 프로젝트 시작", "같은 구조로 모노레포 만들어 줘", "프로젝트 템플릿으로 초기 설정"처럼 요청하거나 `project-template name=... title=...` 형태로 인자를 넘길 때 쓴다. 한 번에 다 만들지 않고, 인자 확인 → 결정 기록 → 설계 승인 → 단계별 계획·승인·오케스트레이션 순서로 진행한다.
---

# project-template

billing-notes 구성(패키지 다섯 개와 그 스택)을 그대로 쓴다. 바꾸는 건 아래 인자와 패키지 선택뿐이다. 예외로 시크릿(1Password → GCP Secret Manager), 외부 리소스와 Worker 배포(wrangler → Pulumi), 웹 스타일(CSS Modules → Tailwind CSS 4), Swift 타입 접두사(`DS` 고정)는 2026-12-02 은솔 결정으로 billing-notes와 다르다. 시크릿과 Pulumi는 포탈 v2(`cat-house/portal`, 아직 배포 전)와 cat.house.infra를 따랐다. Tailwind와 접두사는 선례가 없다. 넷 다 이 템플릿으로는 아직 검증하지 않았다. 처음 쓰는 프로젝트에서 겪은 것은 [lessons.md](references/lessons.md)에 더할 거리로 기록한다. 스택을 바꾸자는 요청이 오면 이 스킬 범위 밖이라고 알리고, 그래도 진행할지 묻는다.

## 호출

```
project-template name=<kebab> title=<한국어> repo=<org/name> packages=<목록> domain=<호스트> bundle=<역도메인> [그 밖의 인자]
```

예: `project-template name=billing-notes title=빌링노트 repo=cat-hou-se/billing-notes packages=server,noti-server,site,app,design-system domain=billing-notes.oh-c.at bundle=cat.house.billingnotes ...`

- `키=값`을 공백으로 나눈다. 값에 공백이 있으면 따옴표로 감싼다.
- 목록 값은 쉼표로 잇고 공백을 넣지 않는다.

## 인자

| 인자 | 형식 | 기본값 | 필수 | 처음 쓰는 단계 |
|---|---|---|---|---|
| `name` | kebab-case. 저장소·npm 스코프·리소스 이름의 뿌리 | 없음 | 필수 | ① |
| `title` | 한국어 표시 이름. 문서 제목, 앱 표시명, API 제목 | 없음 | 필수 | ① |
| `repo` | GitHub `org/name` | 없음 | 필수 | ①(원격 확인은 ⑦) |
| `packages` | `server`, `noti-server`, `site`, `app`, `design-system` 중 쉼표 목록 | 없음(추천: 다섯 개 모두) | 필수 | ① |
| `domain` | 기본 도메인. site는 이 이름, API는 `api.`, 알림은 `noti.`을 붙인다 | 없음 | server·noti-server·site 중 하나라도 있으면 필수 | ① |
| `bundle` | 앱 번들 ID 접두사(역도메인). Debug는 `.dev`, 쇼케이스는 `.design`을 붙인다 | 없음 | app 또는 design-system이 있으면 필수 | ① |
| `sentry_project.<대상>` | Sentry 프로젝트 슬러그. 대상은 `server`, `noti-server`, `site`, `ios`, `android`. 프로젝트와 DSN은 Pulumi가 만든다 | `{{name}}-<대상>` | 선택 | ⑥ |
| `ports` | `<패키지>:<포트>` 쉼표 목록 | `server:4000,noti-server:4100,site:3000,storybook:6006` | 선택 | ① |
| `cf_names` | Cloudflare 리소스 이름 패턴. `{name}`, `{env}`, `{package}`만 쓴다 | `{name}-{env}-{package}` | 선택 | ② |
| `infra_layout` | Pulumi 프로젝트 배치. `single`(`packages/infra` 하나, 포탈 v2) 또는 `package`(Worker 패키지마다 `infra/`, push-server) | `single` | 선택 | ① |

- 필수 인자가 빠지면 추측하지 않는다. AskUserQuestion으로 묻는다.
- 기본값이 있는 인자가 빠져도 조용히 쓰지 않는다. 기본값을 추천안(첫 번째 선택지)으로 두고 확인받는다.
- "처음 쓰는 단계"가 뒤인 인자(Sentry 등)는 그 단계 계획을 쓰기 전까지만 받으면 된다. 착수 때 없다고 멈추지 않는다.
- 형식 검사: `name`은 `^[a-z][a-z0-9-]*$`, `cf_names` 결과는 소문자·숫자·`-`만(Worker·R2 규칙, R2는 6~63자), `bundle`은 점으로 나뉜 소문자 식별자. 어긋나면 이유를 붙여 다시 묻는다.
- 비밀값은 인자로 받지 않는다. release 값은 `pulumi config set --secret`(표준입력)으로, 부트스트랩·dev 값은 `mise run secret:save`로 GCP Secret Manager(프로젝트 `cat-house-infra`)에 넣는다([structure.md](references/structure.md) '시크릿'). DSN은 공개값이라 Pulumi output을 쓴다.

## 자리표시와 파생 값

references의 템플릿은 `{{인자}}` 자리표시를 쓴다. 아래 파생 값은 규칙대로 만든 뒤 착수 질문에서 한 번에 확인받는다.

| 자리표시 | 규칙 | 예(billing-notes) |
|---|---|---|
| `{{Name}}` | `name`을 PascalCase로 | `BillingNotes` |
| `{{scope}}` | `@{{name}}` | `@billing-notes` |
| `{{api_host}}`, `{{noti_host}}`, `{{site_host}}` | `api.{{domain}}`, `noti.{{domain}}`, `{{domain}}` | `api.billing-notes.oh-c.at` |
| `{{device}}` | 공용 AVD·시뮬레이터 이름 = `name` | `billing-notes` |
| `{{pulumi_project}}` | Pulumi 프로젝트 이름이자 KMS 키 이름, Secret Manager ID 앞부분. `single`이면 `name`, `package`면 `{{name}}-<패키지>` | `billing-notes`(ID 예: `billing-notes_release_sentry-auth-token`) |
| `{{sentry_url}}` | Sentry 관리 API 주소. ⑥ 전에 질문한다 | `https://sentry.in.cat-hou.se/`(homepage) |
| `{{sentry_org}}`, `{{sentry_team}}` | Sentry 조직·팀 슬러그. ⑥ 전에 질문한다 | `sentry`, `sentry`(homepage) |
| `{{prefix}}` | Swift 접두사. 묻지 않고 `DS`로 고정한다(2026-12-02 은솔 결정). 컴포넌트 타입에는 SwiftUI 등과 이름이 겹칠 때만 붙인다([stack.md](references/stack.md) design-system native). Skip 회피용 이름(`AccessibilityTraits.DSNone`, `DSAndroid<이름>.kt`)에는 항상 붙인다 | `DSButton`, `Card` |
| `{{android_pkg}}` | Skip `ANDROID_PACKAGE_NAME`. 질문한다 | `billing.notes` |

## 패키지 선택

billing-notes는 다섯 개를 모두 만든 경우만 검증했다. 일부만 고르면 아래 표대로 빼고, "근거 없음" 조합은 진행 전에 질문한다.

| 패키지 | 기대는 것 | 없으면 빠지는 것 |
|---|---|---|
| server | 없음 | `openapi` 태스크, site·app의 `generate` 의존, D1·R2(Pulumi), ⑥ API 배포 |
| noti-server | server(토큰 저장, 서비스 바인딩) | ⑤ 발송, server의 orval 내부 클라이언트, KV |
| site | server(헬스체크 대상), design-system react(④ 이후) | 웹 도메인, CORS 허용 오리진, site 배포 |
| app | server, design-system native(쇼케이스가 `packages/app/Showcase/`에 있음) | 공용 기기 준비, Skip·Java·Swift 린트 도구, `test:android`, ⑤ 수신 |
| design-system | 캔버스. native와 쇼케이스는 app 도구에 기댐 | ④ 전체, 임시 화면 스켈레톤 교체 |

- 근거 없음(질문 대상): server 없는 site·app·noti-server, app 없는 design-system(native·쇼케이스를 둘지와 위치), site·app이 모두 없는 design-system, design-system 없는 site·app(토큰 없이 Tailwind 기본 테마만 쓸지).
- app과 design-system이 둘 다 없으면 공용 기기, Swift 도구, `.swiftformat`·`.swiftlint.yml`을 만들지 않는다.
- ⑤는 server·noti-server·app이 모두 있을 때만, ⑥은 Worker 패키지가 하나라도 있을 때만 한다.
- Pulumi 프로젝트(`infra_layout`)는 항상 만든다. Sentry 프로젝트는 모든 구성에 있고, Cloudflare 리소스와 Worker 배포는 고른 패키지에 맞춘다. `package` 배치인데 Worker 패키지가 없으면(app·design-system만) `single`로 한다.

## 절차

### 0. 인자와 사전 점검

1. 인자를 파싱하고 위 규칙으로 검사한다. 빠진 것과 파생 값을 AskUserQuestion으로 묻는다(질문 하나에 배경, 추천안, 이유).
2. 대상 위치를 확인한다. 새 저장소를 만들지 기존 빈 저장소를 쓸지, 경로를 묻는다. 경로와 워크트리 이름에 한글이 들어가면 경고한다([lessons.md](references/lessons.md) '한글 경로').
3. 로컬 준비 상태를 확인하고 결과를 보여 준다: mise, Xcode와 iOS 런타임, Android SDK와 시스템 이미지, gcloud 로그인과 ADC(`gcloud auth login`, `gcloud auth application-default login`), `cat-house-infra`의 Secret Manager 읽기·쓰기 권한(`gcloud secrets list --project=cat-house-infra --limit=1`), KMS 키 `{{pulumi_project}}`(키링 `infra-ci`)와 state 버킷 `gs://cat-house-infra-pulumi-state` 접근, tailnet 연결(Sentry 관리 API가 사설망), infra 저장소 선행 작업([structure.md](references/structure.md) 'Pulumi'. 실행 전 은솔 승인 후 infra 세션에 맡긴다), GitHub 저장소 요금제(비공개 저장소 Actions), Cloudflare 계정과 zone, Apple 유료 개발자 계정, Firebase. 없는 건 사용자가 할 일로 정리한다. 고른 패키지에 필요한 것만 본다.

### 1. 결정 기록과 설계

1. [decisions.md](references/decisions.md)의 '착수' 질문을 묻는다. 한 번에 4개 이하로 묶는다.
2. 답을 [structure.md](references/structure.md)의 `docs/fixed` 목록대로 결정 기록으로 쓴다. 템플릿의 billing-notes 고유값은 자리표시로 바꾼 값만 쓴다.
3. 설계 문서 `docs/superpowers/specs/YYMMDD_초기-구조-설정.md`를 쓴다. 의도, 목표·비목표·반목표, 제약, 검토한 대안, 단계별 설계, 병렬화, 완료 기준을 담는다. 단계는 [phases.md](references/phases.md)에서 고른 패키지에 맞는 것만 넣는다.
4. 사용자 승인을 받는다. 승인 뒤 바뀐 내용은 설계 문서 끝 '승인 후 변경 사항' 절에 날짜와 함께 쌓고, 그 절이 본문보다 우선한다고 적는다.
5. 결정 기록과 설계를 각각 커밋한다.

### 2. 단계 진행(①~⑧)

단계마다 같은 순서로 한다. 다음 단계를 미리 시작하지 않는다.

1. 단계 계획 `docs/superpowers/plans/YYMMDD_초기-구조-설정-<번호>-<단계>.md`를 쓴다. 정확한 버전, 전역 제약, 리뷰 중점, 태스크별 파일·인터페이스·검증 명령·커밋을 담는다. 버전은 [stack.md](references/stack.md) 기준표를 출발점으로 하되 실행 시점에 다시 확인한다.
2. 그 단계의 질문([decisions.md](references/decisions.md))을 묻고 답을 `docs/fixed`에 먼저 기록한다.
3. 계획 승인을 받는다.
4. orca `/orchestration`으로 Codex 워커에게 태스크를 맡긴다. 의존 없는 태스크는 병렬로 띄운다. 규칙은 [agent-rules.md](references/agent-rules.md).
5. 워커 결과를 diff, 테스트 로그, 스크린샷으로 직접 검증하고 작업 브랜치에 병합 커밋으로 합친다. 합친 뒤 통합 브랜치에서 다시 검증한다.
6. 계획 문서에 결과와 실행 중 생긴 결정을 기록하고 커밋한다. 다 쓴 워커 워크트리를 정리한다.
7. 단계 검증 기준([phases.md](references/phases.md))을 모두 통과해야 다음 단계로 간다.

Skip·Storybook·CI를 다루는 단계를 시작하기 전에 [lessons.md](references/lessons.md)를 읽고 해당 회피책을 계획의 전역 제약에 넣는다.

### 3. 마무리(⑧)

- 실행 중 새로 겪은 함정과 바뀐 결정을 정리해 이 스킬에 반영할 거리를 은솔에게 제안한다. 스킬 파일은 승인 없이 고치지 않는다.
- 남긴 임시 폴더, 공용 기기 상태, 열린 워크트리를 보고한다.

## 하지 말 것

- 인자나 결정을 추측해서 채우기. `docs/fixed`에 규칙이 있는 것만 직접 정한다.
- 여러 단계를 한 계획이나 한 워커에 몰아넣기
- billing-notes 고유값(도메인, 번들 ID, secret ID, DSN, 기기 이름)을 새 프로젝트에 남기기. 끝날 때 `rg`로 확인한다.
- Secret Manager 쓰기, config secret 설정, KMS 키 생성, infra 저장소 변경, Pulumi up(배포), push, PR 생성, 병합을 직전 확인 없이 하기
- 버전을 `latest`, 범위(`^`, `~`), 메이저만으로 적기

## references

| 파일 | 언제 읽나 |
|---|---|
| [structure.md](references/structure.md) | ①과 결정 기록을 쓸 때. 폴더 트리, 루트·패키지 문서 템플릿, 설정 파일, 파일 이름 규칙 |
| [stack.md](references/stack.md) | 단계 계획에 스택과 버전을 적을 때 |
| [decisions.md](references/decisions.md) | 착수와 각 단계 질문을 만들 때 |
| [agent-rules.md](references/agent-rules.md) | `docs/fixed/에이전트-운영.md`·`Git-작업-방식.md`를 쓸 때와 오케스트레이션할 때 |
| [lessons.md](references/lessons.md) | Skip, Storybook, pnpm, CI, 병합을 다루기 전에 |
| [phases.md](references/phases.md) | 설계 문서와 단계 계획을 쓸 때, 단계 완료를 판정할 때 |
