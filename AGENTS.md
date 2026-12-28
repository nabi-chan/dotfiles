# chezmoi 소스 레포

적용 방법, 스크립트 실행 순서, 관리하는 설정 목록은 `README.md`(영문 `README.en.md`)에 있다.

## 규칙

- 설정 값은 `.chezmoidata/<영역>/*.yaml` 에 두고 템플릿과 스크립트는 데이터만 읽게 한다. 데이터 구조를 바꾸면 아래 `.chezmoidata` 구조를, 스크립트나 관리하는 설정을 바꾸면 `README.md` 와 `README.en.md` 의 해당 부분(적용 방법, 스크립트 순서, 적용된 설정)을 같이 고친다
- 폰트는 Homebrew cask 가 있으면 Brewfile 에, 없으면 `Library/Fonts/` 에 폰트 파일을 바로 두고 라이선스는 `<폰트>.LICENSE` 로 둔다(`.chezmoiignore` 로 배포 제외)
- 스크립트 번호: `00`·`01`·`02` 최초 1회 준비(Homebrew, Touch ID sudo, Rosetta), `10` brew bundle, `20` mise 도구, `30` 스킬, `35` 플러그인, `40` MCP, `50` macOS defaults, `55` Spotlight·Time Machine 제외, `60` 앱 defaults, `70` Setapp 점검
- 정해진 동기화 정책
  - 스킬: yaml 과 엄격히 일치시킨다(목록 밖 전역 스킬 삭제)
  - Homebrew: 설치만 하고 Brewfile 에서 뺀 패키지는 지우지 않는다
  - 플러그인: 설치만 하고 yaml 에서 뺀 플러그인은 지우지 않는다
  - MCP: yaml 에서 뺀 서버는 자동으로 지우지 않는다
  - 자체 동기화가 있는 앱(Magnet)은 chezmoi 로 관리하지 않는다
  - Orca 설정은 SQLite 안에 있어서 관리하지 않는다
- 시크릿이 든 파일은 추가하지 않는다(`~/.config/gh/hosts.yml`, `~/.config/codexbar/http-server.json` 등)
- 주석은 코드만 봐서는 모르는 이유와 정책만 쓴다. 코드나 파일 이름을 되풀이하는 주석은 쓰지 않는다
  - 예외: `macos/defaults.yaml`·`apps/defaults.yaml` 은 키 이름만으로 역할을 알기 어려워서 도메인과 키마다 위 줄에 `# 역할` 주석을 단다. 확인하지 못한 설명은 `(추정)` 을 붙인다
- `run_onchange` 스크립트는 주석만 바꿔도 다음 apply 때 다시 실행된다

## `.chezmoidata` 구조

하위 폴더의 yaml은 모두 템플릿 데이터로 합쳐진다. 폴더 이름은 데이터 키에 붙지 않는다.
chezmoi가 이 폴더의 파일을 전부 데이터로 읽기 때문에 yaml이 아닌 파일(README 등)을 두면 apply가 실패한다.

### `agents/`

- `skill.yaml`: 전역 에이전트 스킬 목록
  - `skills_cli_version`: skills CLI 버전
  - `skill_sources[]`: `source`(GitHub 저장소) 또는 `path`(이 레포 안 로컬 스킬 폴더), `skills`(생략하면 전부)
  - 목록에 없는 전역 스킬은 직접 설치한 것까지 모두 지운다.
- `plugin.yaml`: `agent_plugins[]`(`name`, `marketplace`, `source`). Claude Code와 Codex에 모두 설치하고, yaml에서 뺀 플러그인은 지우지 않는다.
- `mcp.yaml`: `mcp_servers`. yaml에서 뺀 서버는 지우지 않는다.

### `apps/`

- `setapp.yaml`: `setapp_apps[]`(`name`, `domain`)
- `defaults.yaml`: `app_defaults`에 `도메인: {키: 값}`으로 앱 설정을 적는다.
  - 사용자가 정하는 설정만 넣는다. 상태값(기록, 창 위치, 캐시), 마이그레이션·온보딩 플래그, 용도를 모르는 키, 시크릿은 넣지 않는다.

### `macos/`

- `defaults.yaml`: `macos_defaults`에 macOS 설정을 적는다.
- `exclusions.yaml`: `macos_index_exclusions`. Spotlight·Time Machine에서 제외할 폴더(홈 기준 경로). 목록에서 빼도 이미 넣은 제외는 지우지 않는다.

`app_defaults`·`macos_defaults` 값 타입은 `.chezmoitemplates/defaults-write.tmpl`이 정한다.


| yaml 값               | defaults 타입 |
| -------------------- | ----------- |
| `true`/`false`       | `-bool`     |
| 정수                   | `-int`      |
| 소수(`42.0`)           | `-float`    |
| 문자열                  | `-string`   |
| 목록                   | `-array`    |
| `{ data: '<JSON>' }` | `-data`     |


도메인 앞에 `currentHost/`를 붙이면 `defaults -currentHost write`로 쓴다.

### `shell/`

- `env.yaml`: `shell_env`. `~/.zprofile`에서 export한다.
- `path.yaml`: `shell_paths`. `~/.zprofile`에서 PATH 앞에 붙인다. 아래에 있을수록 앞에 온다.
- `alias.yaml`
  - `shell_aliases`: `~/.zshrc`의 `zplug load` 뒤에 정의해서 플러그인 alias보다 우선한다.
  - `shell_tty_aliases`: TTY이고 에이전트 셸(`CLAUDECODE`, `CODEX_THREAD_ID`, `CODEX_SANDBOX`, `PI_CODING_AGENT`, `AI_AGENT`)이 아닐 때만 건다.

## 검증

- 스크립트를 고치면 `chezmoi execute-template < <파일> | bash -n` 으로 확인한다
- defaults yaml 을 고치면 현재 기기 값(`defaults export`)과 대조해서 바뀌는 키를 보고한다
- 전체 `chezmoi apply` 는 sudo 를 묻거나 Dock·Finder 를 재시작하는 스크립트가 있어서 사용자에게 맡긴다. 에이전트는 `chezmoi apply <대상 파일>` 로 필요한 파일만 적용한다
