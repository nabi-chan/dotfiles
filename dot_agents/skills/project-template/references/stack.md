# 스택과 버전

## 버전 원칙

- 모든 도구와 의존성은 정확한 버전으로 고정한다. `latest`, `^`, `~`, 메이저만 적기는 금지다.
- "최신"은 **배포된 지 24시간이 지난 가장 높은 안정 버전**이다. 고르기 전에 실제 배포 시각을 확인한다. pnpm `minimumReleaseAge` 기본값을 유지하고 `minimumReleaseAgeExclude`는 두지 않는다.
- CLI·런타임은 mise, npm 의존성은 `pnpm-lock.yaml`, SwiftPM은 `exact:`로 고정한다.
  - Skip 템플릿은 `skip-fuse`, `skip-fuse-ui`, `skip-model`을 `from: "1.0.0"`으로 만들고 `Package.resolved`를 gitignore한다. billing-notes는 이걸 그대로 뒀다. 새 프로젝트에서는 `exact:`로 바꿀지, `Package.resolved`를 커밋할지 질문한다.
- GitHub Actions는 커밋 SHA로 고정하고 뒤에 `# vX.Y.Z` 주석을 단다. `jdx/mise-action`의 mise 버전도 고정한다.
- 업그레이드는 `mise upgrade --bump`처럼 명시적으로 한다.
- 라이브러리 API는 기억 대신 `node_modules`의 실제 타입과 패키지 문서를 읽고 쓴다(예: TanStack Table v9는 `useTable`·`tableFeatures`, v8의 `useReactTable`이 아님).

## 루트

| 영역 | 선택 |
|---|---|
| 패키지 매니저 | pnpm workspace |
| 태스크 러너 | Turborepo |
| TS/JS/JSON/CSS 린트·포맷 | Biome |
| CLI·런타임 | mise(node, pnpm, gcloud, pulumi, Swift 패키지가 있으면 skip, swiftformat, swiftlint, java) |
| 외부 리소스·배포 | Pulumi(`infra_layout`, state GCS + secrets GCP KMS). Worker 배포도 Pulumi. [structure.md](structure.md) 'Pulumi' |
| 시크릿 | GCP Secret Manager(`cat-house-infra`), `gcpsm://` 참조 템플릿. [structure.md](structure.md) '시크릿' |
| TS 스크립트 실행 | tsx |
| TypeScript | 최신 7.x. 도구 호환 문제가 생기면 원인을 정리해 질문 |
| 테스트 | Vitest 한 버전으로 통일 |
| 버전 관리 | changesets(private 포함, `privatePackages.version`·`tag` 켬) |
| Swift 린트 | SwiftFormat + SwiftLint(루트 공통 설정) |

## 패키지

| 패키지 | 역할 | 스택(README 표 문구) |
|---|---|---|
| app | iOS와 Android 앱 | Swift, SwiftUI, Skip Fuse |
| server | 앱과 사이트가 공유하는 API | Hono, Cloudflare Workers, Drizzle, D1, R2 |
| noti-server | 푸시 알림 발송 릴레이 | Hono, Cloudflare Workers, KV, FCM, APNs |
| site | OAuth 콜백 등 웹 기능 | React, TanStack Start, Tailwind CSS, Cloudflare Workers |
| design-system | 디자인 토큰과 공용 UI 컴포넌트 | Style Dictionary, Base UI, Tailwind CSS, Storybook, SwiftUI |
| infra | 외부 리소스(Sentry, Cloudflare) | Pulumi |

### server

- Cloudflare Workers, Hono + `@hono/zod-openapi`, 문서 화면 `@hono/swagger-ui`, D1 + Drizzle ORM, R2
- 모든 API에 `/v1`. 명세 `GET /v1/api-docs/schema.json`, 문서 `GET /v1/api-docs`, OpenAPI 3.1.0, `info.title` `{{title}} API`, `info.version` `1.0.0`
- 이름 규칙: operationId `<동사><대상>` PascalCase(`GetHealth`), 스키마 `<동사><대상>Request/Response`(`GetHealthResponse`)
- `createApp()`을 Worker 진입점과 명세 추출 스크립트가 함께 쓴다. 추출 결과 `openapi.json`은 Biome로 포맷해서 커밋한다.
- 폴더: `src/index.ts`, `src/modules/<기능>/{route,schema,service}.ts`, `src/shared/{db,storage,lib}`, `src/db/schema`. FSD 미적용
- `GET /v1/health`: `{ status: "ok"|"degraded", checks: { db, storage }, timestamp }`. 모두 ok면 200, 하나라도 error면 503 `degraded`. db는 D1 `select 1`, storage는 R2에 없는 키(`__health__`)를 `head`
- 환경 변수 `STAGE`: `dev`(로컬 `wrangler dev`, `wrangler.jsonc` vars) / `release`(Pulumi가 Worker 바인딩으로 넣음). Secret Manager secret ID의 `<환경>`과 같다. `wrangler.jsonc`에는 로컬 설정만 두고 `env.release`를 두지 않는다.
- CORS: dev는 모든 오리진, release는 `https://{{site_host}}`만
- noti-server 호출: 서비스 바인딩 `NOTI_SERVER`, noti-server `openapi.json`으로 orval(fetch 모드) 클라이언트 생성
- 테스트: Vitest + `@cloudflare/vitest-plugin`(옛 이름 `vitest-pool-workers`는 쓰지 않음). workerd에서 D1·R2 포함 통합 테스트, `testTimeout` 30초
- `compatibility_date`는 설정일로 고정
- Drizzle: `drizzle-kit generate`로 마이그레이션 SQL, 로컬은 `wrangler d1 migrations apply --local`. 원격 적용 방식은 ⑥ 전에 질문

### noti-server

- FCM/APNs 발송 릴레이. 기기 토큰은 server가 저장하고(`POST /v1/devices`), noti-server는 발송하고 무효 토큰 목록을 돌려준다.
- 구조와 명세 방식은 server와 같다. 명세 제목 `{{title}} 알림 API`, `openapi.json` 커밋
- Android FCM HTTP v1, iOS APNs 직접 발송(.p8로 ES256 JWT, HTTP/2). Workers에서 안 되면 FCM 경유로 바꾼다. 라이브러리 대신 참고 구현을 보고 직접 구현한다.
- 액세스 토큰 캐시 KV(바인딩 `CACHE`), secret `FCM_SERVICE_ACCOUNT_JSON`, `APNS_PRIVATE_KEY`, `APNS_KEY_ID`, `APNS_TEAM_ID`
- 헬스체크 `checks`: `cache`, `fcm`, `apns`(설정 여부만, 값 노출 금지). 로컬에 자격 증명이 없으면 503이 정상
- 공개 도메인 발송 API는 ES256 JWT가 있어야 허용한다. 내부 호출은 서비스 바인딩

### site

- Cloudflare Workers, React + TanStack Start(`@cloudflare/vite-plugin`)
- FSD(`src/app`, `pages`, `widgets`, `features`, `entities`, `shared`), `src/routes`는 FSD 페이지를 잇는 얇은 레이어. steiger + `@feature-sliced/steiger-plugin`
- API 클라이언트: orval TanStack Query 훅 모드(fetch). 출력 `src/shared/api/generated`(gitignore). 라우트 트리 `routeTree.gen.ts`도 생성물이라 gitignore
- server 주소는 `VITE_API_BASE_URL`. `.env.development`(로컬 `http://localhost:<server 포트>`)와 `.env.production`(`https://{{api_host}}`)을 커밋한다.
- 스타일: Tailwind CSS 4(`@tailwindcss/vite`). 진입 CSS에서 `@import "tailwindcss"`와 `{{scope}}/design-system`의 `tokens.css`·`theme.css`를 가져오고, `@source`로 design-system react 빌드 결과를 스캔한다. 클래스 병합은 design-system이 export하는 `cn()`을 쓴다. UI는 `{{scope}}/design-system` react
- 테스트: Vitest + Testing Library(jsdom)

### app

- Swift + SwiftUI + Skip **Fuse**(Swift를 Android용으로 네이티브 컴파일). React Native + Expo는 design-system Base UI가 웹 전용이라 기각했다.
- `skip init --native-app`, `--module-tests`, fastlane 메타데이터 포함. Skip 관례 폴더를 쓰고 `src/`는 두지 않는다.
- 모듈: `{{Name}}`(앱 UI), `{{Name}}Model`(로직, 생성 API 클라이언트)
- 빌드 구성(iOS·Android 같은 ID)

  | 빌드 | 번들 ID | 표시명 | server |
  |---|---|---|---|
  | Debug | `{{bundle}}.dev` | `{{title}}_개발` | `http://localhost:<server 포트>`(Android는 `adb reverse`) |
  | Release | `{{bundle}}` | `{{title}}` | `https://{{api_host}}` |

  - Debug만 로컬 http 허용(iOS ATS 예외, Android cleartext). Release 결과물의 Info.plist와 merged manifest로 확인한다.
- 최소 지원과 Swift: billing-notes는 iOS 18.0, Android minSdk 29·targetSdk 37, swift-tools-version 6.4, Swift 6 언어 모드. 착수 때 다시 묻는다.
- API 클라이언트: Apple swift-openapi-generator CLI를 `Tools/OpenAPIGenerator` 도구 패키지로 빌드해 turbo `generate`에서 미리 생성한다(SwiftPM 빌드 플러그인 미사용). 출력 `Sources/{{Name}}Model/Generated`(gitignore). 전송은 swift-openapi-urlsession
- 푸시: skip-firebase(`SkipFirebaseMessaging`). Sentry: skip-sentry(iOS sentry-cocoa, Android sentry-android)
- UI: design-system native Swift 패키지. 쇼케이스 앱은 `packages/app/Showcase/`의 별도 Skip 프로젝트(모듈 `{{Name}}Design`, 번들 `{{bundle}}.design`, 표시명 `{{title}}_디자인`, server에 접속하지 않음)
- 테스트: Swift Testing. 기본 `test`는 macOS(`swift test --disable-xctest`), Android는 `test:android`(`skip test --adb ... --android-serial "$ANDROID_SERIAL"`, 실행 전 AVD 이름 확인과 `adb reverse`)
- 도구: Skip CLI는 mise(`github:skiptools/skip`), Xcode·Android SDK는 로컬 설치본. APNs에 Apple 유료 개발자 계정이 필요하다.

### design-system

- 진실의 원천은 Claude artifacts 캔버스. 캔버스 변경 없이 UI 코드를 고치지 않는다.
- 세 파트
  - `tokens`: 캔버스 `tokens.json`을 `src/tokens/canvas-tokens.json`으로 가져와 커밋 → 스크립트가 DTCG로 변환 → Style Dictionary가 `tokens.css`(CSS 변수, 라이트·다크), `theme.css`(Tailwind `@theme inline`으로 테마 이름을 토큰 변수에 연결), Swift 코드를 생성(변환물·생성물은 커밋 안 함)
  - `react`: Base UI(`@base-ui/react`)의 모든 컴포넌트 + 의도적 추가(`Skeleton` 등). Tailwind 유틸리티 + `theme.css` 토큰, 변형은 CVA, 클래스 병합은 `cn()`(`clsx` + `tailwind-merge`, `src/react/lib/cn.ts`에서 export), 상태는 Base UI `data-*`(Tailwind `data-[...]:` 변형). 클래스 접두사는 두지 않는다(2026-12-02 은솔 결정). Storybook은 `@tailwindcss/vite`를 Vite 설정에 넣고 preview에서 진입 CSS를 가져온다
  - `native`: SwiftUI Swift 패키지. 루트 `Package.swift`, 타깃 경로 `src/native/...`, 테스트는 루트 `Tests/`(`skip test` 요구). 모듈 `{{Name}}Component`, `{{Name}}Token`
  - 타입 이름 접두사 `DS`(2026-12-02 은솔 결정): 컴포넌트 타입 이름이 SwiftUI, SkipFuseUI, Foundation 중 하나의 공개 타입과 같으면 `DS`를 붙이고(예: `DSButton`, `DSToggle`, `DSText`, `DSLabel`, `DSMenu`), 겹치지 않으면 붙이지 않는다(예: `Card`, `Chip`, `Badge`). 판정: macOS SDK에서 `printf 'import SwiftUI\n_ = <이름>.self\n' | swiftc -typecheck -`의 출력에 `cannot find '<이름>' in scope`가 없으면 겹치는 이름이다(제네릭 타입은 인자 추론 오류로 실패하므로 성공 여부로 판정하지 않는다). Android 빌드용 SkipFuseUI는 SwiftUI 이름을 그대로 옮기므로 SwiftUI 판정을 따른다. react 컴포넌트 이름에는 접두사를 붙이지 않는다.
- 배포 형태: react는 `dist`(ESM, 타입, `tokens.css`, `theme.css`). 유틸리티 CSS는 쓰는 쪽(site)이 `@source`로 스캔해 만든다. 캔버스용으로 React·Base UI·컴포넌트를 IIFE 하나에 넣은 번들과, 컴포넌트 소스를 스캔해 컴파일한 Tailwind CSS를 따로 만들고 `window.{{Name}}.mount`로 그린다(React 19에 UMD 없음). Tailwind preflight가 캔버스 페이지와 충돌하면 ④에서 다시 질문한다.
- native 원칙: 플랫폼 기본 컨트롤을 쓰지 않고 토큰으로 직접 그린다. 데스크톱 전제 컴포넌트(Menubar, NavigationMenu, ContextMenu, PreviewCard, Tooltip, ScrollArea)는 이름을 유지하고 모바일 UI로 바꾼다. 완료 기준은 react와 동작·상태·접근성(VoiceOver/TalkBack) 동등
- 오버레이는 iOS·Android 공용 오버레이 호스트(화면 루트)로 직접 그린다. Android TalkBack 동등성은 Android 전용 Kotlin(Compose) 보조 코드 + Skip Fuse Kotlin↔Swift 브리지로 한다.
- 테스트: react는 Vitest + Testing Library(jsdom, 기본 `test`), Storybook 인터랙션 테스트는 `@storybook/addon-vitest`(Playwright Chromium, headless)로 별도 `test:storybook`. native는 Swift Testing + 쇼케이스 iOS·Android 스크린샷을 캔버스 모바일 열과 비교
- 아이콘(billing-notes 선택): Remix Icon. 웹 `@remixicon/react` + 얇은 `Icon` 래퍼, 앱은 쓰는 SVG만 `remixicon` 패키지에서 에셋 카탈로그로 복사(커밋하는 원본은 아이콘 이름 목록)
- Storybook 포트 6006

## Sentry

| 대상 | SDK |
|---|---|
| server, noti-server | `@sentry/cloudflare` |
| site | `@sentry/tanstackstart-react` |
| app | skip-sentry(iOS sentry-cocoa, Android sentry-android) |

- 오류·크래시, tracing, 릴리스 빌드의 소스맵(site, Worker)과 dSYM/ProGuard 매핑(app) 업로드. `tracesSampleRate` release 1.0
- `environment` `dev`/`release`. **dev(로컬)에서는 SDK를 초기화하지 않는다.** 테스트로 확인한다.
- 릴리스 이름 `<패키지>@<버전>+<git 짧은 SHA>`, app은 `{{bundle}}@<앱 버전>+<빌드 번호>`. 버전은 changesets가 관리하는 package.json 버전
- 설정: Worker는 바인딩 `SENTRY_DSN`·`SENTRY_RELEASE`를 Pulumi가 넣는다(로컬 `wrangler.jsonc`에는 없어서 dev에서는 꺼짐). site 브라우저용 `VITE_SENTRY_DSN`, `VITE_STAGE`는 Pulumi output을 옮겨 커밋한다. ⑥ 전까지는 비워 두고, DSN이 비면 SDK를 초기화하지 않는다.
- 프로젝트와 DSN은 Pulumi가 만든다. DSN은 output을 설정에 옮겨 커밋한다.
- 업로드 인증 토큰은 Secret Manager `{{pulumi_project}}_release_sentry-auth-token`. 업로드는 Pulumi up(CI)에서 하고, CI는 WIF로 읽는다.

## billing-notes 기준 버전(2026-11-21~22, 참고값)

실행 시점에 위 '최신' 규칙으로 다시 확인한다. 아래 값을 그대로 복사하지 않는다.

| 영역 | 버전 |
|---|---|
| mise 도구 | mise 2026.11.11, node 26.13.1, pnpm 12.21.0, skip 1.9.21, swiftformat 0.64.7, swiftlint 0.65.1, java 27.0.1.1+4 |
| mise 도구(cat.house.infra 2026-11-26, 추가분) | gcloud 594.0.0 |
| infra(포탈 v2 2026-11-28) | pulumi(mise)·@pulumi/pulumi 3.278.0, @pulumi/cloudflare 6.24.0, @pulumi/command 1.3.0, @cat-hou-se/pulumi 0.1.0, @cat-hou-se/pulumi-cloudflare 0.2.1, @cat-hou-se/pulumi-sentry 0.1.0 |
| Tailwind(2026-12-02 확인) | tailwindcss 4.3.5(2026-11-06 배포), @tailwindcss/vite 4.3.5(2026-11-06), tailwind-merge 3.7.2(2026-11-30. 3.7.3은 2026-12-01 배포라 24시간 전), clsx 2.1.1(2024-04-23) |
| 루트 npm | turbo 2.11.13, @biomejs/biome 2.6.8, @changesets/cli 3.0.3 |
| 공통 | typescript 7.0.2, vitest 5.1.1, tsx 4.23.15, @types/node 26.6.6, orval 8.48.0, wrangler 4.165.0 |
| server·noti-server | hono 4.13.19, @hono/zod-openapi 1.6.3, @hono/swagger-ui 0.6.2, zod 4.6.7, drizzle-orm 0.45.4, drizzle-kit 0.31.11, @cloudflare/vitest-plugin 1.8.5, @cloudflare/workers-types 5.20261120.1, @sentry/cloudflare 11.15.0 |
| site | @tanstack/react-start 1.169.7, @tanstack/react-router 1.170.46, @tanstack/react-query 5.108.1, react·react-dom 19.3.1, vite 8.3.8, @vitejs/plugin-react 6.3.0, @cloudflare/vite-plugin 1.70.1, steiger 0.10.0, @feature-sliced/steiger-plugin 0.8.2, @sentry/tanstackstart-react 11.15.0 |
| 웹 테스트 | @testing-library/react 16.3.3, @testing-library/dom 10.4.2, @testing-library/jest-dom 8.0.0, @testing-library/user-event 14.6.13, jsdom 31.0.1 |
| design-system | style-dictionary 5.8.0, @base-ui/react 1.9.0, class-variance-authority 0.7.1, clsx 2.1.1(+ 위 Tailwind 표), storybook·@storybook/* 10.6.8, @vitest/browser·@vitest/browser-playwright 5.1.1, playwright 1.65.1, @remixicon/react 4.9.0, remixicon 4.9.1, react-imask 7.6.1, @tanstack/react-table 9.3.1 |
| app(SwiftPM) | swift-tools-version 6.4, swift-openapi-generator 1.14.4, swift-openapi-runtime 1.13.4, swift-openapi-urlsession 1.4.0, skip-sentry 0.2.0, skip-fuse-ui 1.19.4(당시 해석 결과) |
| 환경 | Xcode 27.2, iOS 27.3 런타임, Android system image android-37.0 |
| Actions | actions/checkout v7.0.1, jdx/mise-action v5.2.10, changesets/action v2.1.2(모두 SHA 고정) |
