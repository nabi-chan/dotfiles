# 구조와 문서 템플릿

고른 패키지만 만든다. 자리표시는 SKILL.md의 인자·파생 값 표를 따른다.

## 폴더 트리

```
/
├─ README.md
├─ AGENTS.md
├─ CLAUDE.md -> AGENTS.md              심볼릭 링크
├─ DESIGN.md -> docs/fixed/디자인.md   심볼릭 링크(design-system이 있을 때)
├─ mise.toml  package.json  pnpm-workspace.yaml  turbo.json  biome.json  .gitignore
├─ .swiftformat  .swiftlint.yml        app 또는 design-system이 있을 때
├─ .changeset/config.json              ⑦
├─ .github/workflows/{ci,release}.yml  ⑦
├─ .github/{ci-check.sh,release-tag.mjs}  ⑦
├─ scripts/secret/{save,inject,run,_lib.sh,test.sh}
├─ docs/
│  ├─ fixed/<주제>.md                  전역 결정 기록(진실의 원천)
│  └─ superpowers/{specs,plans}/YYMMDD_<주제>.md
└─ packages/
   ├─ server/        Hono Worker API          src/ 있음
   ├─ noti-server/   Hono Worker 푸시 릴레이  src/ 있음
   ├─ site/          TanStack Start Worker    src/ 있음(FSD)
   ├─ app/           Swift + Skip Fuse        Sources/ Tests/ Darwin/ Android/ Tools/ Showcase/
   ├─ design-system/ tokens / react / native  src/{tokens,react,native} + 루트 Package.swift, Tests/
   └─ infra/         Pulumi 프로젝트 {{pulumi_project}}  Pulumi.yaml, Pulumi.release.yaml, src/<리소스>/*.ts
                     (`infra_layout=package`면 이 폴더 대신 Worker 패키지마다 `infra/`)
```

## 패키지 공통 규칙

- 모든 패키지에 `README.md`, `AGENTS.md`, `CLAUDE.md -> AGENTS.md`, `docs/fixed/스택.md`, `docs/superpowers/specs/`, `docs/superpowers/plans/`를 둔다. 빈 폴더는 `.gitkeep`.
- `src/` 필수 규칙은 두지 않는다. 소스 폴더는 도구 관례를 따른다(app은 Skip 관례, design-system Swift 테스트는 루트 `Tests/`).
- npm 이름은 `{{scope}}/<폴더명>`, 모두 `private: true`. 외부 npm 배포는 하지 않는다.
- 한 패키지만 쓰는 설정(mise, .gitignore 등)은 그 패키지에, 둘 이상이 쓰는 것만 루트에 둔다.
- FSD는 site에만 적용한다(steiger로 검사).

## 문서 파일 이름

- 결정 기록: `docs/fixed/<주제>.md`. 주제는 한국어, 단어는 `-`로 잇는다. 예: `docs/fixed/에이전트-운영.md`
- 설계: `docs/superpowers/specs/YYMMDD_<주제>.md`. 예: `261121_초기-구조-설정.md`
- 계획: `docs/superpowers/plans/YYMMDD_<주제>.md`. 단계 계획은 `YYMMDD_초기-구조-설정-<번호>-<단계>.md`. 예: `261121_초기-구조-설정-2-server.md`
- 루트와 각 패키지에 똑같이 적용한다.
- 규칙 내용은 `AGENTS.md` 한 곳에만 쓴다. `CLAUDE.md`는 링크다(`test -L`로 검증).

## 결정 기록 형식

```markdown
# <주제>

- 결정일: YYYY-MM-DD
- 상태: 확정
- 변경 이력: (바뀐 경우) 무엇이 왜 바뀌었는지와 날짜

- 결정 본문. 사용자가 정한 항목은 "(YYYY-MM-DD 사용자 결정)"을 붙인다.
```

- 나중에 바뀐 결정은 지우지 말고 고쳐 쓴 뒤 변경 이력이나 날짜 괄호를 남긴다.
- 충돌하면 전역 `docs/fixed`가 패키지 `docs/fixed`보다 우선한다.

### 전역 `docs/fixed` 목록

| 파일 | 내용 | 조건 |
|---|---|---|
| `모노레포.md` | 도구, 버전 고정, 포트, 폴더 구조, 패키지 공통 규칙, 문서 이름, 에이전트 문서 | 항상 |
| `에이전트-운영.md` | [agent-rules.md](agent-rules.md) | 항상 |
| `Git-작업-방식.md` | [agent-rules.md](agent-rules.md) 'Git' | 항상 |
| `시크릿-관리.md` | 아래 '시크릿' | 항상 |
| `테스트.md` | Vitest 통일, 패키지별 테스트, 시간 제한, Biome·Swift 린트 규칙 | 항상 |
| `버전-관리.md` | changesets, 태그·Release, 초기 버전, PR 검사 범위 | 항상 |
| `API-계약.md` | OpenAPI 명세·이름 규칙·생성 흐름, 생성 코드 미커밋 | server |
| `배포.md` | Cloudflare 배포, 도메인, 리소스 이름 규칙, 직전 확인 | Worker 패키지 |
| `Pulumi.md` | 아래 'Pulumi'. 프로젝트·스택, state·KMS, 관리 리소스, CI up | 항상 |
| `Sentry.md` | 대상별 DSN·프로젝트, 범위, 릴리스 이름, 업로드 토큰, 설정 변수, SDK | 항상 |
| `푸시-알림.md` | 발송 경로, 테스트 발송 보호, 준비 상태 | server+noti-server+app |
| `디자인.md` | 원칙(캔버스 먼저), 디자인 방향, 로딩 UI, 아이콘, 디자인 시스템 구성 | design-system |

패키지 `docs/fixed/스택.md`의 내용은 [stack.md](stack.md)를 따른다.

## 루트 `AGENTS.md` 템플릿

```markdown
# {{title}} 작업 규칙

## 진실의 원천

[전역 결정 기록](docs/fixed)과 각 패키지의 `docs/fixed`를 확인한다. 충돌하면 전역 결정 기록이 우선한다.

## 의사결정과 오케스트레이션

[에이전트 운영 규칙](docs/fixed/에이전트-운영.md)을 따른다. 결정이 필요하면 배경을 정리해 AskUserQuestion으로 묻는다. Claude가 설계·오케스트레이션·검증을 맡고, Codex가 Orca의 `/orchestration`과 `/orca-cli`를 통해 구현한다. 의존 관계가 없는 작업은 워커, 서브에이전트, 조사, 도구 호출 모두 병렬로 실행한다. 공용 기기를 쓰거나 같은 파일 또는 lockfile을 수정하는 작업은 순서대로 진행한다.

## 디자인

UI 코드를 바꾸기 전에 Claude artifacts의 디자인 캔버스를 먼저 바꾼다. [DESIGN.md](DESIGN.md)는 [디자인 결정 기록](docs/fixed/디자인.md)을 가리킨다.

## 패키지

| 패키지 | 역할 | 스택 |
|---|---|---|
(고른 패키지만. 역할·스택 문구는 stack.md의 패키지 표)

## 공용 기기

Android AVD와 iOS 시뮬레이터는 모두 `{{device}}`를 쓴다. 한 번에 한 워커만 사용한다.

## 시크릿

시크릿은 Pulumi state, `Pulumi.release.yaml` config secret, GCP 프로젝트 `cat-house-infra`의 Secret Manager에 나눠 둔다. Secret Manager는 `mise run secret:*`로만 다룬다. 쓰기 전에 매번 확인을 받는다. [시크릿 관리](docs/fixed/시크릿-관리.md)를 따른다. 외부 리소스와 Worker 배포는 Pulumi가 맡는다. [Pulumi](docs/fixed/Pulumi.md)를 따른다.

## 작업 범위와 문서

요청 범위 안에서 최소한으로 변경한다. 문서, 주석, 커밋 메시지는 한국어로 작성한다. 임시 파일은 `temp.local/<목적>` 아래에 두고 작업이 끝나면 지운다.

결정 기록의 경로는 `docs/fixed/<주제>.md`다. 설계와 계획은 각각 `docs/superpowers/specs/YYMMDD_<주제>.md`와 `docs/superpowers/plans/YYMMDD_<주제>.md`에 둔다. [모노레포 규칙](docs/fixed/모노레포.md)을 따른다.
```

- design-system이 없으면 '디자인' 절을 뺀다. app·design-system이 없으면 '공용 기기' 절을 뺀다.
- docs/fixed를 그대로 복사하지 말고 요약과 링크만 둔다.

## 패키지 `AGENTS.md` 템플릿

```markdown
# <패키지> 작업 규칙

이 패키지는 <역할> 역할을 맡는다. [루트 작업 규칙](../../AGENTS.md)을 따른다.

## 결정 기록

- [스택](docs/fixed/스택.md)
- (이 패키지와 관련된 전역 결정 기록 링크. 예: server는 API 계약, 배포, 테스트, Sentry)

## (선택) 구조와 검증

- 이 패키지에서만 쓰는 생성·검증 명령. 예: `pnpm generate --filter {{scope}}/site`
```

## README

- 루트: 한 줄 소개, 패키지 표, 시작하기(`mise install`, `pnpm install`, `pnpm dev`), 버전 관리와 CI(`pnpm changeset`, 저장소 Actions 권한 설정, 로컬 `pnpm ci:check`), SwiftLint 제외 경로 추가법(Swift 패키지가 있을 때), 문서 위치
- 패키지: 역할과 스택, 실행·생성·검증 명령, 직접 실행할 때 먼저 돌려야 하는 선행 태스크(예: app은 design-system `tokens`)

## 루트 설정 파일

### `mise.toml`

```toml
[tools]
node = "<정확한 버전>"
pnpm = "<정확한 버전>"
gcloud = "<정확한 버전>"
pulumi = "<정확한 버전>"
# app 또는 design-system이 있을 때
"github:skiptools/skip" = "<정확한 버전>"
swiftformat = "<정확한 버전>"
swiftlint = "<정확한 버전>"
java = "<정확한 버전>"

[task_config]
includes = ["scripts"]
```

- wrangler는 mise에 두지 않는다(Worker 패키지 devDependency). Gradle은 gradlew가 관리한다.

### `package.json`

- `name: "{{name}}"`, `private: true`, `packageManager: "pnpm@<정확한 버전>"`
- 스크립트: `build`·`dev`·`lint`·`typecheck`·`test`·`test:android`·`generate`는 `turbo run <이름>`, `format: "biome format --write ."`, ⑦에서 `changeset`, `version`(`changeset version && pnpm install --lockfile-only`), `release:tag`, `ci:check`
- devDependencies: `turbo`, `@biomejs/biome`, ⑦에서 `@changesets/cli`

### `pnpm-workspace.yaml`

```yaml
packages:
  - packages/*

allowBuilds:
  # pnpm이 차단했다고 보고한 패키지만 true/false로 적는다. 예: esbuild, workerd
```

### `turbo.json` 태스크

| 태스크 | dependsOn | outputs | 기타 |
|---|---|---|---|
| `build` | `^build`, `generate`, `tokens` | `dist/**`, `.output/**`, `storybook-static/**` | |
| `typecheck`, `test` | `^build`, `generate`, `tokens` | | |
| `test:android` | `^build`, `generate`, `tokens` | | `cache: false` |
| `lint`, `generate`, `tokens` | | | 패키지 turbo.json에서 보강 |
| `openapi` | | `openapi.json` | server, noti-server |
| `dev` | `generate`, `tokens` | | `cache: false`, `persistent: true` |

- site·app의 패키지 `turbo.json`(`extends: ["//"]`)에서 `generate`가 `{{scope}}/server#openapi`에 의존하고, 입력에 `../server/openapi.json`을 넣는다.

### `biome.json`

공백 2칸, 줄 길이 100, 큰따옴표, 세미콜론 항상, `recommended`, VCS 연동(`useIgnoreFile`). Tailwind 지시어(`@theme`, `@source`, `@utility` 등)를 파싱하도록 `css.parser.tailwindDirectives: true`를 켠다. `**/*.md`, `**/*.html`, 캔버스 사본, 캔버스 토큰 원본과 픽스처는 제외한다.

### Swift 설정

- `.swiftformat`: `--indent 2`, `--swiftversion <버전>`, `--exclude **/Generated,**/.build,**/Android/build`
- `.swiftlint.yml`: `strict: true`, `indentation_width: 2`, opt-in `indentation_width`, `empty_count`, `explicit_init`, `first_where`, `closure_spacing`, `sorted_imports`, `unused_import`, `vertical_whitespace_closing_braces`. `excluded`에 생성·빌드 경로를 저장소 루트 기준 경로와 `**/` 패턴 둘 다 넣는다.
- 패키지 lint 스크립트: `swiftlint lint --strict --config ../../.swiftlint.yml --use-alternative-excluding <경로들>`와 `swiftformat --lint . --config ../../.swiftformat`

### `.gitignore`

`node_modules/`, `.turbo/`, `dist/`, `.output/`, `storybook-static/`, `.wrangler/`, `.build/`, `.swiftpm/`, `DerivedData/`, `*.xcuserstate`, `xcuserdata/`, `Android/build/`, `Android/.gradle/`, `.gradle/`, `local.properties`, `temp.local/`, `.dev.vars`, `.env*.local`, `*.p8`, `*service-account*.json`, 생성 코드 경로(site API, app API, DS 토큰), `.DS_Store`, 그리고 `!*.tpl`

검증: `printf '.dev.vars\na.p8\nx-service-account-y.json\n.env.local\n.dev.vars.tpl\n' | git check-ignore --stdin -v`에서 앞의 4개만 나와야 한다.

## 시크릿(`docs/fixed/시크릿-관리.md`와 `scripts/secret`)

cat.house.infra `docs/fixed/시크릿-관리.md`와 포탈 v2 `docs/fixed/20261128_인프라-Pulumi.md`를 따른다. 1Password는 쓰지 않는다. 명령 구현은 cat.house.infra `scripts/secret`을 출발점으로 한다. (2026-12-02 은솔 결정)

- 보관 위치(infra 규칙)
  - Pulumi가 만드는 값(D1 ID, Sentry DSN, 리소스 토큰 등): Pulumi state에만 둔다. 다른 스택 값은 `@cat-hou-se/pulumi-*`의 ref로 읽는다.
  - 이 스택만 쓰는 외부 발급 release 값(APNs .p8, FCM 서비스 계정, 서명 개인키 등): `Pulumi.release.yaml`의 config secret(`cat-house:` 네임스페이스, KMS 암호문). Worker 바인딩은 Pulumi가 넣는다.
  - 부트스트랩·공유 값(Pulumi 프로바이더용 Sentry 토큰 등)과 로컬 개발용 dev 값: GCP 프로젝트 `cat-house-infra`의 Secret Manager. 프로젝트마다 GCP 프로젝트를 따로 두지 않는다.
- config secret은 화면을 거치지 않고 넣는다: `gcloud secrets versions access latest --secret=<ID> --project=cat-house-infra | pulumi config set --secret <키>` 또는 `pulumi config set --secret <키> < <파일>`. 암호문은 git 기록에 남으니 KMS 권한이 새면 과거 값까지 교체한다.
- Secret Manager 규칙
  - 모든 gcloud 명령과 스크립트는 `--project=cat-house-infra`를 내부에 고정한다.
  - secret ID: `{{pulumi_project}}_<환경>_<용도>`. `<환경>`은 `release` 또는 `dev`, `<용도>`는 소문자 kebab-case. 예: `billing-notes_release_sentry-auth-token`, `billing-notes_dev_apns-private-key`. dev 값도 Secret Manager에 둔다. (2026-12-02 은솔 결정)
  - 라벨: `project=cat-house-infra`, `stage=<환경>`, `package=<패키지>`, `pulumi={{pulumi_project}}`. 여러 패키지가 같이 쓰는 값은 `package`를 뺀다. label 값에는 소문자·숫자·`_`·`-`만 쓴다.
  - 설명은 annotation `description`에 둔다. 값 하나당 secret 하나다. 파일은 내용을 그대로 값으로 두고, ID에 확장자를 붙이지 않는다.
- 저장소에는 `gcpsm://<secret ID>` 참조만 담은 템플릿(`*.env.tpl`, `.dev.vars.tpl` 등. 줄 형식은 `KEY=gcpsm://...`, 빈 줄, `#` 주석)을 커밋한다. 로컬 평문(예: `.dev.vars`)은 `secret:inject`로 만든다(gitignore 대상, 권한 600). `op://` 참조는 거부한다.
- 명령(mise 파일 태스크, `#USAGE` 주석, 쓰기 전 `y/N`, 모두 `--dry-run`, 값은 로그와 dry-run에서 `***`)
  - `mise run secret:save --stage <dev|release> --purpose <용도> [--package <패키지>] --description '<쓰임새>' [--file <경로>] [--value-stdin] [--delete-source] [--yes] [--no-override]`
    - ID는 `{{pulumi_project}}_<stage>_<purpose>`로 만든다. `infra_layout=package`면 `--package`에서 Pulumi 프로젝트(`{{name}}-<패키지>`)를 정한다.
    - 값은 숨김 프롬프트, 표준입력, `--file`로만 받고 gcloud에는 `--data-file=-`로만 넘긴다. 명령줄 값 옵션은 두지 않는다. 빈 값은 거부한다.
    - secret이 없으면 `--replication-policy=automatic`으로 만들고, 있으면 라벨과 설명을 갱신하고 새 버전을 더한다.
    - 파일은 저장한 뒤 다시 읽어 `cmp`로 대조하고 원본 삭제를 묻는다. `--yes`면 묻지 않고 `--delete-source`가 있을 때만 지운다. `--no-override`는 같은 ID가 있으면 쓰지 않고 성공으로 끝낸다.
  - `mise run secret:inject <템플릿> <출력>`: 출력이 gitignore 대상이 아니면 실패
  - `mise run secret:run --env-file <템플릿> [--env-file ...] -- <명령>`: 템플릿 값을 환경변수로 넣고 실행(예: `pulumi preview --stack release`). 같은 키는 뒤 템플릿이 이긴다.
- `test.sh`와 `_lib.sh`는 실행 권한을 주지 않는다(주면 mise 태스크로 노출된다).
- CI(GitHub Actions)는 GitHub secret을 쓰지 않는다. `google-github-actions/auth`로 WIF 인증(`vars.GCP_WORKLOAD_IDENTITY_PROVIDER`, `vars.GCP_SERVICE_ACCOUNT`)을 한 뒤 `gcloud secrets versions access`로 읽고 `::add-mask::`로 가린다. WIF 인증은 시크릿을 읽는 단계보다 앞에 둔다.
- 커밋해도 되는 값: D1 ID, Cloudflare 계정·zone ID, Sentry DSN·org·project 슬러그, 번들 ID, 서명 공개키. 커밋하면 안 되는 값: Sentry auth token, Cloudflare API 토큰, APNs .p8, FCM 서비스 계정 JSON, 서명 개인키

## Pulumi(`docs/fixed/Pulumi.md`)

포탈 v2(`packages/infra`, 2026-11-28 은솔 결정)와 cat.house.infra `docs/fixed/Pulumi.md`를 따른다. (2026-12-02 은솔 결정)

- 위치(`infra_layout` 인자, 착수 때 고른다)
  - `single`(추천, 포탈 v2): `packages/infra`(npm `{{scope}}/infra`, private) 하나. Pulumi 프로젝트 `{{name}}`, 소스 `src/`
  - `package`(push-server): Worker 패키지마다 `infra/`와 `Pulumi.yaml`. Pulumi 프로젝트 `{{name}}-<패키지>`. KMS 키와 Cloudflare 토큰도 패키지 수만큼 생긴다.
- 스택은 `release` 하나. 배포된 dev 환경은 두지 않고, 개발은 로컬(`wrangler dev`, 로컬 D1·R2·KV)에서만 한다. `wrangler.jsonc`는 로컬 개발 설정만 담는다.
- 런타임: nodejs + pnpm + `nodeargs: --import tsx`, TypeScript, config 네임스페이스 `cat-house:`. 진입점에서 `@cat-hou-se/pulumi`의 `collect()`를 부르고, 리소스 파일이 `outputs`를 export한다.
- state `gs://cat-house-infra-pulumi-state`, secrets provider `gcpkms://projects/cat-house-infra/locations/global/keyRings/infra-ci/cryptoKeys/<Pulumi 프로젝트>`. 이 저장소는 GCP 리소스를 만들지 않는다.
  - 키가 생기기 전에는 `stack init`이 실패한다. 뼈대에서는 `Pulumi.release.yaml`에 `secretsprovider` 줄만 두고, 키가 생긴 뒤 `pulumi stack init release --secrets-provider <주소>`로 생긴 `secretsprovider`·`encryptedkey`를 커밋한다.
- 관리 리소스(2026-12-02 은솔 결정, 포탈 v2와 같음)
  - Sentry: 대상별 프로젝트와 키(`@cat-hou-se/pulumi-sentry`). DSN은 Worker 바인딩으로 넣고, site·app이 쓸 DSN은 output을 설정에 옮겨 커밋한다.
  - Cloudflare: D1·R2·KV, Worker(`cloudflare.Worker` + `WorkerVersion`, 빌드한 번들), 바인딩(DSN, `STAGE`, `SENTRY_RELEASE`, config secret), 커스텀 도메인. 원격 D1 마이그레이션 방식은 선례가 없어서 ⑥ 전에 질문한다.
- 프로바이더 인증: Cloudflare 토큰은 cat.house.infra pulumi-cloudflare가 이 프로젝트 전용 AccountToken을 만들어 넘긴다(ref 또는 config secret `cat-house:cloudflareApiToken`). Sentry 토큰은 Secret Manager `{{pulumi_project}}_release_sentry-auth-token`을 `secret:run`이나 CI에서 환경변수로 넣는다.
- infra 저장소 선행 작업(실행 전 은솔 승인, infra 세션에 맡김): KMS 키와 IAM(은솔 계정과 CI 서비스 계정에 `roles/cloudkms.cryptoKeyEncrypterDecrypter`), 전용 Cloudflare 토큰과 권한 목록, Secret Manager 항목 생성 권한, 이 저장소 GitHub Actions의 WIF 신뢰(state 버킷, KMS, Secret Manager 읽기), ref를 읽는다면 그 스택의 state·KMS 읽기 권한
- 실행: 로컬은 gcloud ADC + tailnet 연결(Sentry 관리 API가 사설망) 상태에서 preview만 한다. up은 CI Release에서만 한다. Worker 패키지나 Pulumi 패키지가 릴리스되면(`single`은 `{{scope}}/infra` 하나를, `package`는 그 패키지 스택을) WIF 인증 → `ci_release_tailscale-oauth-*`로 tailnet 연결(`tag:ci`) → 빌드 → `pulumi up --yes --stack release` 순서다. (2026-12-02 은솔 결정)
