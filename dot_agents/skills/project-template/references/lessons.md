# 함정과 회피책

billing-notes 초기 설정(①~④, 추가 컴포넌트, ⑦)에서 실제로 겪은 것이다. 각 항목은 증상 → 원인 → 회피책 순서다. 버전이 붙은 항목은 그 버전 기준이라 새 버전에서 고쳐졌는지 먼저 확인하고, 아직 그대로면 단계 계획의 전역 제약에 넣는다. ⑤ 푸시와 ⑥ 배포는 billing-notes에서 아직 실행 전(2026-11-22 기준)이라 항목이 없다.

## Skip Fuse (app, design-system native)

### 빈 `AccessibilityTraits` 무한 재귀 (skip-fuse-ui 1.19.4)

- 증상: Android에서 메뉴 행을 쓰는 오버레이, Tabs, Collapsible을 열면 메인 스레드 SIGSEGV. 스택에 `_swift_getGenericMetadata`가 반복된다. iOS·macOS는 정상
- 원인: `AccessibilityTraits`를 배열 리터럴(`[]` 포함)이나 `init()`으로 만들면 `init()`이 `self = []`를 불러 무한 재귀한다.
- 회피: Android에서 컴파일되는 코드는 빈 특성 대신 `rawValue: 0` 상수(예: `AccessibilityTraits.DSNone`)를 쓴다. 소스에 빈 리터럴이 없는지 검사하는 테스트를 둔다. upstream 제보 거리다.

### 수동 Kotlin 파일 이름 충돌

- 증상: Android에서 `ClassNotFoundException`, 일부 Swift 타입이 APK에서 사라짐
- 원인: 타깃의 `Skip/` 아래 수동 `.kt` 파일이 같은 타깃 Swift 파일과 이름이 같으면, Skip이 생성하는 같은 이름의 Kotlin 파일을 덮어쓴다.
- 회피: 수동 Kotlin 파일 이름을 Swift 파일과 겹치지 않게 짓는다(예: `DSAndroid<이름>.kt`). 새 `.kt`를 넣을 때마다 같은 이름 Swift 파일이 없는지 확인한다.
- 주의: 이 오류가 위의 재귀 크래시를 가리고 있었다. 하나를 고친 뒤 같은 화면을 다시 기기에서 연다.

### 중첩 `ViewThatFits` ANR

- 증상: 큰 글자 배치에서 Android 앱 응답 없음(ANR)
- 원인: 중첩 스택 안의 `ViewThatFits`가 Compose 고유 치수 계산을 반복한다.
- 회피: native에서는 `ViewThatFits` 대신 정해진 규칙(접근성 글자 크기 판정, 자릿수 등)으로 배치를 고른다. iOS는 `dynamicTypeSize.isAccessibilitySize`, Android는 `LocalDensity.current.fontScale >= 1.5`

### `Font.custom(size:relativeTo:)` 크기 누적

- 증상: Android에서 글자가 기대보다 계속 커진다.
- 원인: Skip Android에서 `relativeTo:`의 글자 크기 배율이 누적 적용된다(billing-notes 기록에는 증상과 회피만 있고 내부 원인 분석은 없다).
- 회피: Android 경로는 `Font.custom(size:)`를 쓰고 큰 글자 대응은 위의 규칙으로 직접 한다.

### Android 가변 글꼴 굵기

- 증상: Android에서 일부 글자가 지나치게 가늘거나 토큰 굵기가 반영되지 않는다.
- 원인(기록 기준): 가변 TTF만으로는 토큰 굵기가 반영되지 않아 굵기별 XML 리소스를 더했다. 그 뒤에도 공용 글꼴 도우미가 가변 TTF에 합성 굵기를 붙여 굵기별 XML을 우회했다.
- 회피: `res/font/<글꼴>_<굵기>.xml`처럼 굵기별 XML 글꼴 리소스를 만들고 굵기마다 그 리소스를 고른다. 합성 굵기(`.bold()` 등)를 덧붙이지 않는다. 모든 화면에서 굵기를 기기로 확인한다.

### 그 밖의 Skip 제약

- SwiftUI 기본 팝오버를 쓸 수 없다 → 공용 오버레이 호스트(화면 루트)로 직접 그린다.
- Compose 접근성 노드 포커스 API가 internal이다 → Android 팝업·시트는 별도 접근성 창(Compose Popup/Dialog)으로 띄워 시스템이 초기 포커스를 주게 한다. Dialog 안 키보드 가림은 Dialog 창 안에서 뷰포트를 잰다.
- iOS는 SwiftUI로 글꼴 kern 표를 끌 수 없다(`.kerning(0)`, AttributedString kern 0, 글꼴 기능 설정 모두 실패) → 숫자 전용 뷰를 UILabel + NSAttributedString `.kern: 0`으로 그린다. Android는 Kotlin 브리지의 `fontFeatureSettings`
- `skip test`는 패키지 루트 `Tests/`를 요구한다 → `src/` 필수 규칙을 두지 않는다.
- swift-openapi-generator + URLSession 전송은 Skip Fuse Android에서 동작했다. 그래도 ③에서 기기 호출을 조기 게이트로 둔다.
- Android 한 글자 비숫자 붙여넣기는 일반 입력과 구별되지 않는다(MaskedInput류 입력 서식 제약). 알려진 제약으로 기록한다.

### Android 로컬 접속

- 증상: Debug 앱이 `10.0.2.2`의 로컬 server에 못 붙는다.
- 원인: Android 17(API 37)부터 targetSdk 37 앱이 로컬 네트워크에 붙으려면 `ACCESS_LOCAL_NETWORK` 런타임 권한이 필요하다.
- 회피: Android Debug도 `localhost`로 접속하고, 개발·테스트 스크립트가 AVD 이름을 확인한 뒤 `adb reverse tcp:<포트> tcp:<포트>`를 건다.

## 한글 경로

- 증상
  - Storybook 인터랙션 테스트(addon-vitest)가 `No test suite found`로 전부 실패
  - SwiftLint `excluded`가 적용되지 않아 빌드·생성 폴더까지 검사
- 원인: 워크트리 경로에 한글이 있었다(예: Orca 워크스페이스 이름).
- 회피
  - 워크트리와 워크스페이스 이름을 영문 kebab-case로 짓는다. 메인 워크트리가 한글이면 Storybook 검증은 영문 경로 워커 워크트리에서 한다.
  - SwiftLint는 `--use-alternative-excluding`으로 돌리고 `excluded`에 저장소 루트 기준 경로를 넣는다.

## pnpm

- `allowBuilds`: 설치 스크립트는 `pnpm-workspace.yaml`의 `allowBuilds`에 적은 것만 돈다. 처음엔 비우고, pnpm이 차단했다고 알린 패키지만 `true`/`false`로 명시한다. billing-notes는 esbuild·workerd `true`, core-js-pure(후원 배너만 출력) `false`
- `minimumReleaseAge`: 기본값 때문에 방금 나온 버전은 설치되지 않는다. 그래서 "최신 = 24시간 지난 버전" 규칙과 맞물린다. 설치 실패를 예외 설정으로 풀지 말고 버전을 다시 고른다.
- wrangler를 mise에 두면 `@cloudflare/vite-plugin`·`@cloudflare/vitest-plugin`의 peer 의존성과 어긋난다 → Worker 패키지 devDependency로만 둔다.
- Biome가 `JSON.stringify` 출력을 그대로 두지 않는다 → 명세 추출 스크립트가 쓴 뒤 `biome format --write openapi.json`을 돌린다. 안 하면 재생성 diff가 생긴다.

## 테스트

- Radio jsdom 정리 경합: 방향키로 선택을 바꾸면 Base UI가 다음 애니메이션 프레임에 표시기 상태 업데이트를 예약한다. 테스트가 먼저 끝나 jsdom이 정리되면 React 스케줄러가 `window`에 접근해 실패한다(CI 첫 실행에서만 드러남) → 표시기 전환 시작 상태가 풀릴 때까지 기다리고, 테스트 끝에 React 루트를 언마운트한다.
- Select 간헐 실패: `findByRole` 직후 `toBeVisible`이 팝업 열림보다 먼저 돈다 → 팝업이 열린 상태를 기다린 뒤 검사한다.
- Storybook 인터랙션 테스트는 부하가 클 때(빌드 직후, 여러 워커 동시 실행) 간헐 실패한다 → PR 검사 CI에서 빼고 로컬·워커에서 직렬로 돌린다. 간헐 실패는 넘기지 말고 재현 조건과 함께 기록한다.
- Workers 통합 테스트가 머신 부하 때 5초를 넘긴다 → 통합 테스트만 `testTimeout` 30초
- 생성 클라이언트는 2xx가 아닌 응답을 예외로 다루기 쉽다 → 503 `degraded` 본문을 정상 데이터로 표시하는 테스트를 둔다.

## GitHub Actions

- 증상: 비공개 저장소에서 워크플로 등록·실행이 0건이다.
- 원인: 조직 Actions 정책이나 비공개 저장소 사용량·결제 한도. billing-notes는 요금제를 올린 뒤 동작했다.
- 회피: ① 사전 점검에서 저장소 요금제와 Actions 정책을 확인한다. 막혀 있으면 로컬 `pnpm ci:check`로 진행할지 묻는다. 해결 전에는 changesets 버전 PR·태그·Release도 돌지 않는다.
- changesets/action이 버전 PR을 만들려면 저장소 설정 **Allow GitHub Actions to create and approve pull requests**를 사용자가 켜야 한다. 봇이 만든 PR의 검사가 승인 대기면 **Approve workflows to run**을 누른다.
- `GITHUB_TOKEN`으로 만든 태그·Release는 다른 워크플로를 깨우지 않는다 → 후속 작업은 같은 실행 안에서 하거나 GitHub App 토큰을 쓴다.

## 오케스트레이션과 병합

- Codex 안전 검사 중단: 크래시 기록(tombstone) 분석 같은 작업에서 Codex가 자동 안전 검사로 반복해서 멈췄다 → 같은 방식으로 다시 띄우지 말고 Claude 워커 예외를 사용자에게 묻는다. 크래시 기록은 함수 이름과 소스 위치로 요약해 넘긴다.
- 병합 스크립트 함정
  - 공용 목록 파일을 스크립트로 합치다 원래 마지막 항목을 쉼표 없이 목록 끝으로 밀어 빌드가 깨졌다.
  - 브랜치 끝 커밋을 빠뜨린 채 병합한 적이 있다.
  - 회피: 병합 뒤 `git log <통합>..<워커 브랜치>`가 비었는지 보고, 공용 목록 파일 diff를 직접 읽고, 통합 브랜치에서 빌드·테스트를 다시 돌린다.
- 워커가 'succeeded'라고 보고했는데 캔버스 설계안과 다른 미리보기가 남아 있었다 → 스크린샷을 설계안과 나란히 놓고 비교한다.
- 병렬 워커의 lockfile 충돌 → 통합 때 `pnpm install`로 다시 만든다. 같은 의존성을 여러 워커가 쓰면 의존성 커밋을 먼저 만든다.
- 버그 하나가 다른 버그를 가린다(Kotlin 파일 충돌 → 재귀 크래시) → 고친 뒤 같은 기기 시나리오를 처음부터 다시 돌린다. 회귀로 의심되면 bisect로 회귀인지 기존 결함인지 먼저 가린다.
