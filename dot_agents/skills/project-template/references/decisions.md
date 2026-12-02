# 물어야 하는 결정

billing-notes에서 실제로 물었던 것들이다. `(새 항목)`이 붙은 것만 billing-notes에서 묻지 않았고, 템플릿으로 일반화하면서 더했다. 질문마다 배경을 다시 정리하고, **추천**을 첫 번째 선택지로 둔다. 답은 괄호 안 `docs/fixed` 파일에 기록한다. 고른 패키지와 관계없는 질문은 건너뛴다.

- "billing-notes는 X를 골랐다"는 근거일 뿐 기본값이 아니다. 특히 제품·디자인 결정은 새 프로젝트에서 반드시 다시 묻는다.
- 템플릿 고정 항목(스택 자체)은 묻지 않고, 바꾸고 싶은지만 확인한다.

## 착수(설계 문서 전)

| # | 결정 | 추천 | 기록 |
|---|---|---|---|
| 1 | 패키지 선택과 조합. 근거 없는 조합이면 빠지는 것과 위험을 설명 | 다섯 개 모두 | 모노레포 |
| 2 | (새 항목) 파생 이름 확인: `{{Name}}`, `{{prefix}}`, `{{android_pkg}}`, `{{device}}`, `{{pulumi_project}}`. `{{prefix}}`는 `DS` 고정이라 묻지 않는다 | SKILL.md 규칙값 | 모노레포, 패키지 스택 |
| 3 | 초기 설정 범위: 실제 Cloudflare 배포(D1·R2 생성 포함), 푸시 실제 수신 확인, changesets + GitHub Actions(버전 PR·태그·Release, PR 검사) | 모두 포함(billing-notes) | 설계 문서, 배포, 푸시-알림, 버전-관리 |
| 4 | 비목표: 실제 서비스 기능, OAuth·JWT 발급, 운영 푸시 테스트, 스토어 배포, 임시 화면의 정식 디자인 | billing-notes와 같게 | 설계 문서 |
| 5 | 작업 순서와 병렬화 | ①~⑧, 의존 없는 작업은 병렬 | 설계 문서 |
| 6 | OpenAPI 명세 전달 | 추출한 `openapi.json` 커밋 + turbo 의존(실행 중 서버에서 받기, 별도 계약 패키지는 기각) | API-계약 |
| 7 | 생성 코드 커밋 | 모든 생성 코드는 커밋하지 않고 원본(`openapi.json`, 캔버스 토큰 등)만 커밋 | API-계약 |
| 8 | 문서 파일 이름 언어 | 한국어 주제 | 모노레포 |
| 9 | `src/` 필수 여부 | 두지 않고 도구 관례를 따름 | 모노레포 |
| 10 | 버전 고정 원칙 | 24시간 지난 최신 안정 버전 정확 고정, `minimumReleaseAge` 기본 유지·예외 없음 | 모노레포 |
| 11 | (새 항목) SwiftPM 고정 방식(Skip 템플릿의 `from:`와 gitignore된 `Package.resolved`) | 모두 `exact:`로 고정(이 스킬의 추천. billing-notes는 템플릿대로 둠) | 모노레포 |
| 12 | 로컬 포트 | `ports` 기본값 | 모노레포 |
| 13 | 환경 이름과 Cloudflare 리소스 이름 | `dev`/`release`, `cf_names` 기본값(`-`만 씀) | 배포 |
| 14 | 도메인 배치 | site `{{domain}}`, `api.`, `noti.` | 배포 |
| 15 | 시크릿 규칙 | 보관 3곳(Pulumi state, `Pulumi.release.yaml` config secret, Secret Manager `cat-house-infra`), ID `{{pulumi_project}}_<환경>_<용도>`, 라벨 `project`·`stage`·`package`·`pulumi`, dev 값도 Secret Manager, 쓰기 전 매번 확인([structure.md](structure.md) '시크릿'. 2026-12-02 은솔 결정이라 확인만) | 시크릿-관리 |
| 15-1 | (새 항목) Pulumi 배치 `infra_layout` | `single`(추천, 포탈 v2. KMS 키·토큰·스택이 하나) / `package`(push-server) | Pulumi |
| 15-2 | (새 항목) infra 저장소 선행 작업 목록과 CI 서비스 계정 | [structure.md](structure.md) 'Pulumi' 목록. CI는 저장소 전용 서비스 계정에 이 프로젝트 KMS 키·secret만(추천. 공용 `infra-ci`는 infra secret 전체를 읽음). 실행 전 은솔 승인 후 infra 세션에 맡김 | Pulumi, 시크릿-관리 |
| 16 | 오케스트레이션 | Claude 설계·검증, Codex 구현(orca), 예외는 매번 질문 | 에이전트-운영 |
| 17 | Git 방식 | 단계별 커밋, fixup, 워커는 병합 커밋, main PR은 squash, push·PR·병합 직전 확인 | Git-작업-방식 |
| 18 | 공용 기기 사양 | Android: 기존 기기와 같은 프로필과 최신 시스템 이미지로 `{{device}}` AVD 하나. iOS: 최신 런타임과 그 런타임의 최신 기본 iPhone(Pro·Max·Plus 제외)으로 `{{device}}` 시뮬레이터 하나 | 에이전트-운영 |
| 19 | 기기 조작 방식 | orca 에뮬레이터 스킬(`/orca-emulator`, `/orca-emulator-android`), 포커스 빼앗지 않기 | 에이전트-운영 |
| 20 | Sentry 범위 | 모든 패키지, 오류·tracing·업로드, dev 미초기화, release tracing 100% | Sentry |
| 21 | Sentry 프로젝트 준비 | Pulumi가 대상별 프로젝트와 키를 만들고 DSN을 output으로 냄(2026-12-02 은솔 결정). `{{sentry_url}}`·조직·팀 슬러그와 업로드 주소는 ⑥ 전에 질문 | Sentry, Pulumi |

## ① 루트

- mise 도구를 루트에 둘지 패키지에 둘지: 쓰는 패키지가 2개 이상이면 루트(추천). Android 빌드용 Java 필요 여부는 Skip 요구사항을 보고 애매하면 질문
- Java가 Skip/Gradle과 안 맞을 때 버전 선택: 원인을 정리해 질문
- 시크릿 명령 인자와 동작(`secret:save`·`inject`·`run`·`put`): [structure.md](structure.md) '시크릿'대로(추천)
- Pulumi 뼈대 시점: `single`이면 ①에서 `packages/infra` 뼈대(`secretsprovider` 줄만), `package`면 ②에서 Worker 패키지마다(추천). KMS 키가 생긴 뒤 `stack init`과 로컬 preview

## ② server·noti-server

- 헬스체크 응답 필드, 상태 코드(200/503), 점검 방식(D1 `select 1`, R2 `head __health__`): billing-notes 형식(추천)
- API prefix, 명세·문서 경로, OpenAPI 버전, `info.title`·`info.version`: `/v1`, 3.1.0, `{{title}} API`, `1.0.0`(추천)
- CORS: dev 전체 허용, release는 site 오리진만(추천)
- wrangler 위치: Worker 패키지 npm devDependency(추천. vite·vitest 플러그인의 peer라서)
- noti-server 역할 분담(토큰 저장 server, 발송 noti-server), iOS 발송 경로(APNs 직접, 안 되면 FCM 경유), KV·서비스 바인딩·secret 이름, 공개 발송 API의 ES256 JWT: billing-notes와 같게(추천)
- `POST /v1/push/test` 보호: 허용된 JWT가 있을 때만, 인증이 생기기 전까지 로컬만(추천)
- Workers 통합 테스트 시간 제한: 30초(추천)

## ③ site·app

- 임시 헬스체크 화면 문구(해요체): billing-notes는 `{{title}} 서버 상태`, `확인하고 있어요…`, `정상`/`일부 기능에 문제가 있어요`, `데이터베이스`·`스토리지`, `확인 시각: <timestamp>`, `서버에 연결할 수 없어요` + `다시 시도`. 문구는 새로 묻는다.
- 재시도 횟수: 2회, 테스트에서는 0(추천)
- site 헬스체크 위치: 루트 `/`(추천)
- app 빌드 구성: [stack.md](stack.md) 표(추천)
- 최소 지원 iOS·Android minSdk·targetSdk, swift-tools-version, Swift 언어 모드: 질문(billing-notes는 iOS 18.0, API 29, target 37, 6.4, Swift 6). Android Swift SDK가 그 버전을 지원하지 않으면 다시 질문
- Android Debug 로컬 접속: `localhost` + `adb reverse`(추천. `10.0.2.2`는 targetSdk 37에서 `ACCESS_LOCAL_NETWORK` 권한이 필요)
- 조기 검증 게이트가 실패할 때(Android에서 Swift 생성 클라이언트 호출): 원인과 로그를 정리해 질문

## ④ design-system

캔버스를 그리기 전에 묻는다.

- 디자인 방향: 분위기, 주요 색과 쓰임, 글꼴(웹·iOS·Android 모두 파일 포함 여부), 색 모드. billing-notes는 '단단한 도구', 무채색 + 주황 포인트, 제목 SUITE·본문 SUIT, 처음부터 라이트·다크였다. 새로 묻는다.
- 로딩 UI: 스켈레톤 기본, 스피너는 좁은 곳만(추천)
- 캔버스 형태: 실제 컴포넌트 번들로 돌아가는 실행형, 모바일 열은 상호작용 HTML 모형(추천)
- native 외형·데스크톱 컴포넌트·완료 기준: 직접 그리기, 모바일 변형, react와 완전 동등(추천)
- 쇼케이스 위치: `packages/app/Showcase/` 별도 Skip 프로젝트(추천, app이 있을 때)
- Storybook 인터랙션 테스트: 넣되 별도 `test:storybook`, CI에서는 제외(추천)
- 캔버스 토큰 가져오기: Claude가 캔버스에서 읽어 커밋(추천. artifact 직접 받기는 인증이 필요)
- 캔버스 번들 구조: IIFE + 컴파일한 Tailwind CSS(추천). 클래스 접두사는 두지 않는다(2026-12-02 은솔 결정). preflight가 캔버스 페이지와 충돌하면 그때 질문
- Tailwind 기본 테마: 색·글꼴·반경·그림자는 기본값을 지우고(`--color-*: initial` 등) 토큰만 쓴다(추천)
- tailwind-merge 설정: 토큰 이름이 기본 테마와 다르면 같은 접두사 클래스(`text-<크기>`와 `text-<색>` 등)를 잘못 지울 수 있다. `extendTailwindMerge`로 토큰 그룹을 등록하고 충돌 테스트를 둔다(추천)
- native 동등성 검증: 상태 테스트 + 기기 스크린샷 비교(추천)
- Android 접근성 포커스: Kotlin 브리지와 별도 접근성 창(추천). 브리지가 안 되면 다시 질문
- 아이콘 체계와 전달 방식: billing-notes는 Remix Icon(웹 공식 React 패키지 + 래퍼, 앱은 SVG 사본). 새로 묻는다.
- 도메인 전용 추가 컴포넌트: billing-notes는 Badge, Table, List, Banner, EmptyState, Amount, DatePicker, Calendar, Card, MaskedInput을 넣었다. 제품에 맞게 새로 묻고, 넣는다면 ④ 뒤 별도 계획으로 한다.
- 큰 글자(접근성 글자 크기) 배치 규칙: 캔버스에 먼저 설계하고 승인받기(추천)
- 고정폭 숫자 자리 커닝 끄기: 쓰는 글꼴의 커닝 쌍이 숫자 폭을 흔드는지 측정한 뒤 질문
- 컴포넌트 묶음 나누기와 동시 워커 수: 질문

## ⑤ 푸시

- Firebase 설정 파일(`GoogleService-Info.plist`, `google-services.json`) 커밋 여부: 그 시점에 질문
- Firebase에 등록할 번들 ID: Debug와 Release 둘 다(추천)
- iOS 시뮬레이터에서 원격 푸시가 안 될 때 실기기 사용: 그 시점에 질문
- APNs·FCM 키는 `pulumi config set --secret`(release), 로컬 테스트용은 `secret:save --stage dev`. 쓸 때마다 확인

## ⑥ 배포

- 원격 D1 마이그레이션 방식: 선례가 없어 질문
- `wrangler login` 계정과 zone 확인, 커스텀 도메인 연결: 사용자 확인
- Pulumi 리소스와 Worker 배포는 CI Release의 up으로만 한다(2026-12-02 은솔 결정). ⑦이 먼저 끝나 있어야 한다. 로컬은 preview만
- Sentry 토큰(Secret Manager `{{pulumi_project}}_release_sentry-auth-token`. Pulumi 프로바이더와 소스맵 업로드에 같이 쓸지는 질문) 발급과 저장: 사용자 확인 후
- 실제 배포 실행: 직전에 다시 확인

## ⑦ PR·CI

- 패키지 초기 버전: billing-notes는 app `0.0.1`(Skip.env 표시 버전), 나머지 `0.1.0`. API 명세 버전은 별개
- 태그·Release 시점: 첫 changeset부터, 초기 PR 병합 때는 만들지 않음(추천). 그래서 첫 `pulumi up`은 ⑥ PR의 changeset이 Release될 때다
- PR 검사 범위: Worker 패키지·site·design-system react·infra의 build·test·lint·typecheck, Swift·Skip·Storybook 제외(추천). PR에서 Pulumi preview는 하지 않는다(추천, WIF·tailnet이 필요)
- Release 워크플로: Worker 패키지나 Pulumi 패키지가 Release되면 WIF 인증 → Tailscale 연결 → 빌드 → `pulumi up --yes --stack release`(2026-12-02 은솔 결정). up 실패는 "실패한 작업 다시 실행"
- Actions가 돌지 않을 때 로컬 검증만으로 진행할지: 질문(원인 후보는 [lessons.md](lessons.md))
- push, PR 생성, squash 병합: 각각 직전 확인

## ⑧ 마무리

- 이 스킬에 반영할 변경(새 함정, 바뀐 기본값) 제안 여부
- 전역 규칙으로 올릴 만한 내용 추천 문서를 만들지
