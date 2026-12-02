# 진행 단계

단계마다 계획 문서 → 질문·기록 → 승인 → 오케스트레이션 → 검증 → 기록·커밋 순서로 한다(SKILL.md '단계 진행'). 고른 패키지에 해당하지 않는 태스크는 뺀다.

- 계획 문서 머리에 목표, 구조, 정확한 버전, 설계 링크(설계 문서와 관련 `docs/fixed`), 선행 단계를 적는다.
- '전역 제약'에는 버전 고정, 결정 질의, 리소스 이름, 공용 기기, 포커스 금지, fixup, lockfile 규칙과 해당 [lessons.md](lessons.md) 회피책을 넣는다.
- '리뷰 중점'에는 기술적으로 동작해도 틀리기 쉬운 곳을 3~5개 적고, 어느 태스크의 어떤 테스트가 확인하는지 연결한다.
- 태스크마다 파일, 인터페이스(다음 태스크가 쓰는 이름), 단계별 실행 명령과 기대 결과, 커밋 명령을 둔다.

billing-notes의 실제 순서는 ①②③④ → 추가 컴포넌트 → ⑦ → (⑤⑥ 남음)이었다. ⑥은 Pulumi up을 CI Release에서만 하므로(2026-12-02 은솔 결정) ⑦ 뒤에 한다. ⑤를 ⑦보다 먼저 할지는 착수 때 묻고, 뒤로 가면 별도 PR로 간다.

## ① 루트 (순차, 모든 단계의 기반)

- 태스크
  1. 루트 도구 설정: `mise.toml`, `package.json`, `pnpm-workspace.yaml`, `turbo.json`, `biome.json`, `.gitignore`, Swift 설정([structure.md](structure.md))
  2. 문서 체계와 패키지 뼈대: 루트·패키지 README, AGENTS.md, CLAUDE.md 링크, docs 폴더. package.json은 만들지 않는다(태스크 5의 Pulumi 패키지는 예외).
  3. 공용 기기 준비(app·design-system이 있을 때): 기존 기기 목록을 저장 → `{{device}}` AVD와 시뮬레이터 생성 → 전후 비교
  4. 시크릿 명령 `scripts/secret/*`(dry-run 기반 테스트 먼저)
  5. (`infra_layout=single`) `packages/infra` 뼈대: package.json, `Pulumi.yaml`, `Pulumi.release.yaml`(`secretsprovider` 줄만), `src/index.ts`(`collect()`). KMS 키가 이미 있으면 `stack init`과 리소스 없는 preview까지, 없으면 infra 선행 작업으로 넘긴다. `package`면 ②에서 Worker 패키지마다 한다.
- 검증
  - `mise install && mise ls --current`가 고정 버전으로 성공
  - Pulumi 패키지 말고는 패키지가 없는 상태에서 `pnpm install && pnpm biome check . && pnpm turbo run lint typecheck` 종료 코드 0
  - `git check-ignore` 검사(시크릿 후보 4개만 무시, `*.tpl`은 추적)
  - 루트와 모든 패키지에서 `test -L CLAUDE.md`이고 `readlink`가 `AGENTS.md`
  - 기기 목록 diff에 추가가 `{{device}}` 하나씩뿐이고 삭제 없음
  - `bash scripts/secret/test.sh` 통과(gcloud를 가짜 명령으로 바꾼 dry-run·실패 경로 포함), `mise tasks`에 `secret:save`·`secret:inject`·`secret:run`만 보임
  - `op://` 참조 템플릿과 `gcpsm://` 뒤에 ID가 아닌 값이 있는 템플릿을 거부함
  - (키가 있을 때) `pulumi preview --stack release`가 gcloud ADC로 state와 KMS를 열고 변경 0
  - 실제 Secret Manager 쓰기는 하지 않는다.

## ② server·noti-server

- 병렬: server 뼈대·명세(T1~2)와 noti-server 뼈대(T3) 병렬 → 서비스 바인딩과 생성 클라이언트(T4) → Sentry(T5). 동시에 Claude가 ④-1 캔버스를 시작할 수 있다.
- 산출물: 두 Worker의 `GET /v1/health`, Swagger 문서, 커밋된 `openapi.json`, 로컬 전용 `wrangler.jsonc`(release 설정은 ⑥의 Pulumi), server→noti-server 서비스 바인딩, DSN 바인딩이 있을 때만 켜지는 Sentry
- 리뷰 중점(billing-notes)
  - D1·R2·KV 예외나 자격 증명 없음이 500이 아니라 503 `degraded`인지(실패 주입 테스트)
  - release CORS가 허용되지 않은 오리진에 `Access-Control-Allow-Origin`을 주지 않는지
  - 라우트를 바꾸고 `openapi.json`을 다시 만들지 않으면 테스트가 실패하는지
  - noti-server 헬스체크 본문에 자격 증명 값이 없는지
  - dev에서 Sentry가 초기화되지 않는지
- 검증: 패키지별 `pnpm turbo run build test lint typecheck`, `openapi` 재생성 diff 없음, `pnpm dev`로 두 Worker를 함께 띄워 `curl http://localhost:<server 포트>/v1/health`

## ③ site·app (병렬 2개)

- 병렬: site(T1, T4 Sentry)와 app(T2 뼈대·클라이언트, T3 빌드 구성·기기 검증, T5 Sentry). npm 의존성은 site 워커만 바꾼다.
- site 스타일은 처음부터 Tailwind CSS 4(`@tailwindcss/vite`)로 한다. design-system이 생기기 전에는 Tailwind 기본 테마를 쓰고, ④ 끝에 `theme.css`로 바꾼다.
- 산출물
  - site: TanStack Start + FSD, orval 훅, 루트 `/` 헬스체크 화면(스켈레톤, 재시도 2회, 에러 바운더리)
  - app: Skip Fuse 프로젝트, swift-openapi-generator 클라이언트, 헬스체크 첫 화면, Debug/Release 빌드 구성
- 조기 검증 게이트: `{{device}}` AVD에서 Debug 앱이 로컬 server `/v1/health`를 화면에 표시해야 다음으로 간다. 실패하면 원인과 로그를 정리해 질문한다.
- 리뷰 중점: 503 본문을 정상 데이터로 표시, server가 꺼졌을 때 오류 화면과 '다시 시도', Release에 cleartext·ATS 예외 없음, Android 로컬 주소(`localhost` + `adb reverse`), `generate` 캐시 입력에 `../server/openapi.json`
- 검증: site `steiger`와 테스트, iOS·Android 스크린샷(홈 화면 이름 `{{title}}_개발`, `정상` 표시), `test:android` 통과, Release 결과물 Info.plist·merged manifest 확인

## ④ design-system (캔버스 → 승인 → 구현)

- 순서
  1. Claude가 캔버스(Claude artifact)를 만든다. 디자인 방향 질문([decisions.md](decisions.md) ④)이 먼저다. 토큰(색, 간격, 타이포, 반경, 그림자), 작업 시점 Base UI 문서 기준 전체 컴포넌트, 데스크톱 전제 컴포넌트의 모바일 변형을 담는다.
  2. 사용자 승인
  3. T1 패키지 뼈대 + 토큰 파이프라인(단독)
  4. T2 react 기반(빌드, `tokens.css`·`theme.css`, Tailwind·`cn()`, Storybook, 캔버스 번들과 캔버스 CSS, Button)과 T9 native 기반(Package.swift, 토큰 모듈, 글꼴, 쇼케이스 뼈대) 병렬
  5. 공통 기반(Input, Field, Popover 면, Menu 항목)을 한 워커가 먼저 만든다.
  6. react 묶음 5개와 native 묶음 5개 병렬. 기기 검증은 순서대로
  7. 캔버스를 실제 번들로 다시 발행(Claude) → 승인
  8. 기기 검증: 쇼케이스 전체 화면을 iOS·Android 라이트·다크로 캔버스 모바일 열과 비교, 좁은 폭(320), 가장 큰 글자
  9. 임시 화면 로딩을 DS Skeleton으로 교체(site, app)
- 묶음(billing-notes): ① Button, Toggle, ToggleGroup, Toolbar, Separator, Avatar, Meter, Progress, ScrollArea, Skeleton ② Input, Field, Fieldset, Form, NumberField, OtpField, Checkbox, CheckboxGroup, Radio, Switch ③ Slider, Select, Combobox, Autocomplete, Tabs, Accordion, Collapsible ④ Popover, Menu, ContextMenu, Menubar, NavigationMenu, PreviewCard ⑤ Dialog, AlertDialog, Drawer, Toast, Tooltip
- 기기 확인 목록은 계획 문서에 '실행 중 누적' 절로 쌓는다(TalkBack·VoiceOver 초기 포커스와 복원, 시스템 뒤로 가기, 키보드 가림, 44pt 터치 영역 등).
- 도메인 전용 추가 컴포넌트는 ④가 끝난 뒤 별도 계획(`YYMMDD_추가-컴포넌트-구현.md`)으로 한다. 캔버스 먼저 → 기반 묶음 → 나머지 묶음 react·native 병렬 → 캔버스 재발행·기기 확인·승인
- 검증: `pnpm turbo run tokens build test lint typecheck --filter {{scope}}/design-system`, 생성 Swift 토큰 `swiftc -parse`, `test:storybook`(영문 경로), `test:canvas` 라이트·다크 오류 0, 쇼케이스 macOS·Android 빌드, Storybook 목록 = 캔버스 목록 = 쇼케이스 목록

## ⑤ 푸시 (사용자와 함께, server+noti-server+app일 때)

billing-notes에서 아직 실행하지 않았다(2026-11-22 기준). 설계와 `docs/fixed`만 근거다. 실행하면서 겪은 것은 [lessons.md](lessons.md)에 더할 거리로 기록한다.

- 사용자 진행(에이전트가 단계별 안내): Firebase 프로젝트, iOS·Android 앱 등록(Debug·Release 번들 ID 둘 다), APNs .p8 키, FCM 서비스 계정 키. 받은 파일은 경로만 받아 release 값은 `pulumi config set --secret <키> < <파일>`로 `Pulumi.release.yaml`에, 로컬 테스트용 값은 `secret:save --stage dev --file`로 Secret Manager에 저장(매번 확인)하고 원본을 지운다.
- 병렬 구현: app은 skip-firebase Messaging으로 토큰을 받아 `POST /v1/devices`로 등록, server는 D1 `devices` 테이블과 `POST /v1/push/test`, noti-server는 FCM HTTP v1·APNs 발송과 secret
- 검증: 로컬 server의 `POST /v1/push/test`로 iOS·Android에서 수신. 로컬 noti-server 헬스체크가 `.dev.vars`(`secret:inject`로 `_dev_` 항목 주입) 뒤 200. 시뮬레이터 원격 푸시가 안 되면 실기기를 쓸지 묻는다.

## ⑥ 배포 (직전 재확인, Worker 패키지가 있을 때)

billing-notes에서 아직 실행하지 않았다(2026-11-22 기준).

- 선행: ⑦(Release 워크플로의 Pulumi up), infra 저장소 선행 작업([decisions.md](decisions.md) 착수 15-2)
- 사용자: `{{domain}}` zone이 cat-house Cloudflare 계정에 있는지 확인
- 산출물(Pulumi): Sentry 프로젝트·키, release D1·R2·KV(이름은 `cf_names` 규칙), server·noti-server·site Worker(`WorkerVersion`, 빌드한 번들)와 바인딩(DSN, `STAGE`, `SENTRY_RELEASE`, config secret), 커스텀 도메인, Sentry 소스맵·심볼 업로드. site·app용 DSN은 output을 옮겨 커밋
- 순서: 로컬 preview(tailnet) → changeset 포함 PR → 병합 → 버전 PR 병합 → Release에서 up(각 단계 직전 확인)
- 검증: `https://{{api_host}}/v1/health`, `https://{{site_host}}` 헬스체크 화면, app Release의 운영 호출, 운영 `/v1/push/test` 거부, Sentry 실제 이벤트 수신

## ⑦ PR·CI

- 산출물: `.changeset/config.json`(`privatePackages.version`·`tag` 켬, `baseBranch: main`), 초기 버전, `.github/workflows/ci.yml`(PR·main push에서 `pnpm ci:check`), `.github/workflows/release.yml`(main push → 버전 PR, 봇 버전 PR 병합 → `<패키지>@<버전>` 태그·Release, `{{scope}}/infra` 릴리스면 WIF 인증 → Tailscale → `pulumi up --stack release`), `.github/ci-check.sh`, `.github/release-tag.mjs`, README '버전 관리와 CI'
- 순서: fixup을 합치고(최종 트리 동일 확인) → push 확인 → PR 생성 확인 → Actions 실행 확인 → squash 병합 확인
- 검증: 로컬 `pnpm install --frozen-lockfile && pnpm ci:check` 통과, PR 검사 통과, 병합 뒤 `gh api repos/{{repo}}/git/trees/main`으로 main 반영 확인

## ⑧ 마무리

- 저장소 전체 `pnpm turbo run lint typecheck test build` 통과, `test:android` 통과, `openapi.json` 재생성 diff 없음
- `rg`로 billing-notes 고유값과 자리표시(`{{`)가 남지 않았는지 확인
- 시크릿이 커밋되지 않았는지, 임시 폴더를 정리했는지, 공용 기기에 이 프로젝트 앱만 남았는지(또는 지웠는지) 확인
- 실행 중 바뀐 결정·새 함정을 이 스킬에 반영할 거리로 정리해 제안한다.
