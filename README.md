# `nabi-chan/dotfiles`

[chezmoi](https://www.chezmoi.io)로 관리하는 macOS 개발 환경 설정 모음.

한국어 | [English](README.en.md)

## 시작하기

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply nabi-chan/dotfiles
```

## [`.chezmoiscripts/`](./.chezmoiscripts)

<details class="orca-details">
<summary>스크립트 실행 순서</summary>

| 스크립트 | 하는 일 |
|---|---|
| [`00-install-homebrew`](.chezmoiscripts/run_once_before_00-install-homebrew.sh.tmpl) | Homebrew가 없으면 설치 |
| [`01-enable-touch-id-sudo`](.chezmoiscripts/run_once_before_01-enable-touch-id-sudo.sh.tmpl) | `/etc/pam.d/sudo_local`에 Touch ID 인증 추가 |
| [`02-install-rosetta`](.chezmoiscripts/run_once_before_02-install-rosetta.sh.tmpl) | Rosetta 2가 없으면 설치(인텔 전용 앱 실행용) |
| [`10-brew-bundle`](.chezmoiscripts/run_onchange_after_10-brew-bundle.sh.tmpl) | Brewfile 패키지 설치(이미 깔린 건 업그레이드하지 않음) |
| [`20-mise-install`](.chezmoiscripts/run_onchange_after_20-mise-install.sh.tmpl) | mise로 언어 런타임과 패키지 매니저 설치 |
| [`30-install-agent-skills`](.chezmoiscripts/run_onchange_after_30-install-agent-skills.sh.tmpl) | 에이전트 스킬 설치, 목록에 없는 스킬은 삭제 |
| [`35-install-agent-plugins`](.chezmoiscripts/run_onchange_after_35-install-agent-plugins.sh.tmpl) | Claude Code·Codex에 플러그인 설치(이미 깔린 건 건드리지 않음) |
| [`40-apply-agent-mcp`](.chezmoiscripts/run_onchange_after_40-apply-agent-mcp.sh.tmpl) | Claude Code·Codex에 MCP 서버 등록 |
| [`50-macos-defaults`](.chezmoiscripts/run_onchange_after_50-macos-defaults.sh.tmpl) | macOS 설정을 쓰고 Dock·Finder·메뉴바 재시작 |
| [`55-exclude-from-spotlight-timemachine`](.chezmoiscripts/run_after_55-exclude-from-spotlight-timemachine.sh.tmpl) | AI 도구·캐시 폴더를 Spotlight·Time Machine에서 제외(매번 돌지만 이미 적용돼 있으면 sudo를 묻지 않음) |
| [`60-app-defaults`](.chezmoiscripts/run_onchange_after_60-app-defaults.sh.tmpl) | 앱 설정 쓰기 |
| [`70-check-setapp-apps`](.chezmoiscripts/run_after_70-check-setapp-apps.sh.tmpl) | 아직 설치하지 않은 Setapp 앱 알려 주기 |

</details>

## 적용된 설정

<details class="orca-details">
<summary>Homebrew 패키지</summary>

원본: [`dot_homebrew/Brewfile`](dot_homebrew/Brewfile). Brewfile에서 빼도 이미 깔린 패키지는 지우지 않는다.

| 종류 | 패키지 |
|---|---|
| formula | bat, chezmoi, doggo, eza, fd, gh, just, lazygit, mas, mise, mole, pi-coding-agent, ripgrep, starship, uv, yq, zplug |
| cask | 1Password, Antigravity CLI, Claude, Claude Code, Codex, CodexBar, Figma, SUIT·SUITE 폰트, Google Chrome, Google Drive, Hancom Word, Orca, PDFCraft, rex, Setapp, Slack, Tailscale, UTM, Visual Studio Code, Windows App, Xcodes |
| App Store | 1Password for Safari, Keynote, Magnet, Microsoft Excel·PowerPoint·Word, Numbers, Pages, Refined GitHub, RunCatNeo, TestFlight, 반디집, 유니콘, 카카오톡 |
| VS Code 확장 | Prettier, chezmoi, Fluent OLED, JetBrains Keybindings, Makefile Tools, Material Icon Theme |
| uv tool | claude-swap |

</details>

<details class="orca-details">
<summary>셸 (zsh)</summary>

| 항목 | 원본 | 내용 |
|---|---|---|
| 환경 변수 | [`shell/env.yaml`](.chezmoidata/shell/env.yaml) | `BUN_INSTALL`, `PNPM_HOME`, `ANDROID_HOME`, `ZPLUG_HOME`, dotenv(`.env.local`을 묻지 않고 읽음), `HOMEBREW_NO_ENV_HINTS`, `SSH_AUTH_SOCK`(Bitwarden). `~/.zprofile`에서 내보낸다 |
| PATH | [`shell/path.yaml`](.chezmoidata/shell/path.yaml) | pnpm, bun, `~/.local/bin`, Android SDK(tools, platform-tools). `~/.zprofile`에서 PATH 앞에 붙인다 |
| `~/.zprofile` | [`dot_zprofile.tmpl`](dot_zprofile.tmpl) | Homebrew 환경과 위의 환경 변수·PATH |
| `~/.zshrc` | [`dot_zshrc.tmpl`](dot_zshrc.tmpl) | starship 프롬프트, zplug 플러그인(gh, git, mise, dotenv, 자동 완성, 자동 제안, 문법 강조, 히스토리 검색), `~/.zshrc.local` |
| alias | [`shell/alias.yaml`](.chezmoidata/shell/alias.yaml) | `lg`=lazygit, `j`=just, `jg`=just -g, `gpc`=gh pr create, `gpv`=gh pr view, `gpm`=PR 병합 후 pull |
| 터미널 전용 alias | [`shell/alias.yaml`](.chezmoidata/shell/alias.yaml) | `ls`=eza, `cat`=bat, `dig`=doggo. 에이전트 셸에서는 출력 형식이 바뀌지 않게 걸지 않는다 |

</details>

<details class="orca-details">
<summary>에이전트 (Claude Code, Codex, pi)</summary>

| 항목 | 원본 | 내용 |
|---|---|---|
| 전역 규칙 | [`dot_config/agent/AGENTS.md`](dot_config/agent/AGENTS.md) | `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.pi/agent/AGENTS.md`가 모두 이 파일을 가리키는 심볼릭 링크다 |
| 스킬 | [`agents/skill.yaml`](.chezmoidata/agents/skill.yaml) | anthropics/skills(frontend-design), morluto/rea, nextlevelbuilder/ui-ux-pro-max-skill, obra/superpowers, phuryn/pm-skills, stablyai/orca, uxjoseph/supanova-design-skill, vercel-labs/agent-desktop(agent-desktop, agent-desktop-macos), vercel-labs/skills(find-skills) |
| 플러그인 | [`agents/plugin.yaml`](.chezmoidata/agents/plugin.yaml) | mjmirza/app-store-compliance(Claude Code, Codex) |
| MCP | [`agents/mcp.yaml`](.chezmoidata/agents/mcp.yaml) | 고양이집 포탈, 법제처 국가법령정보 |
| pi 모델 | [`dot_pi/agent/models.json`](dot_pi/agent/models.json) | Mac Studio oMLX(`nabi-macstudio:8000`) 공급자. 키는 `~/.zshrc.local`의 `OMLX_API_KEY`에서 읽는다 |
| 작업 폴더 규칙 | [`workspaces/`](workspaces) | `cat-house`, `personal` |

</details>

<details class="orca-details">
<summary>macOS 설정</summary>

원본: [`.chezmoidata/macos/defaults.yaml`](.chezmoidata/macos/defaults.yaml)

| 분류 | 설정 |
|---|---|
| 입력 | 맞춤법 자동 수정, 첫 글자 자동 대문자, 마침표 자동 입력, 스마트 따옴표·대시 끄기. 키 반복은 빠르게 |
| Dock | 자동 숨기기, 아이콘 크기 42, Spaces 자동 재정렬 끄기 |
| Finder | 새 창은 홈 폴더에서 열기, 폴더를 먼저 정렬, 경로·상태 막대 표시, 목록 보기, 현재 폴더에서 검색, 확장자 변경 경고 끄기 |
| .DS\_Store | 네트워크·USB 드라이브에 만들지 않기 |
| 메뉴바 | 시계에 초 표시 |
| 데스크톱 | 배경화면을 클릭해도 창이 치워지지 않게 |
| 스크린샷 | 창을 찍을 때 그림자 빼기 |
| 트랙패드 | 세 손가락으로 끌기 끄기 |
| sudo | Touch ID로 인증 |
| Spotlight·Time Machine | [`exclusions.yaml`](.chezmoidata/macos/exclusions.yaml)의 AI 도구·캐시 폴더(`~/Library/Caches`, `~/.claude`, `~/.codex` 등) 제외. 터미널에 전체 디스크 접근 권한이 있어야 한다 |

</details>

<details class="orca-details">
<summary>앱 설정</summary>

원본: [`.chezmoidata/apps/`](.chezmoidata/apps)

| 앱 | 설정 |
|---|---|
| [Setapp](.chezmoidata/apps/setapp.yaml) | CleanShot X, PixelSnap 설치 여부 확인 |
| CleanShot X | 캡처 단축키(영역 ⌘⇧3, 창 ⌘⇧4, 올인원 ⌘⇧5), 캡처할 때 데스크톱 아이콘 숨기기, 녹화 옵션(클릭 강조, 키 입력 표시, 컴퓨터 소리), GIF 옵션, 미리보기 팝업 동작 |
| PixelSnap | 단위·비율 표시, 메뉴바 아이콘 숨기기 |
| CodexBar | 제공자 목록([`~/.config/codexbar/config.json`](dot_config/codexbar/private_config.json)), 메뉴바 표시, 사용량 경고·리셋 알림, 원화(KRW) 표시, 터미널은 rex |
| RunCat | 고양이 캐릭터, 메뉴바에 CPU·메모리·저장 공간 표시 |
| rex | 다크 테마, 터미널 글꼴(JetBrainsMono Hangul Nerd Font)·여백·커서, 탭·사이드바 배치, 서버가 꺼지면 자동 재시작, Tailscale로 서버 공개 |

</details>

<details class="orca-details">
<summary>그 밖의 설정 파일</summary>

| 항목 | 원본 | 내용 |
|---|---|---|
| git | [`dot_gitconfig`](dot_gitconfig), [`dot_config/git/executable_ssh-sign`](dot_config/git/executable_ssh-sign) | 사용자 정보, Bitwarden SSH 키로 커밋·태그 서명, 기본 브랜치 `main`, 첫 push 때 원격 브랜치 자동 연결, 전역 gitignore |
| ssh | [`dot_ssh/config`](dot_ssh/config) | Bitwarden SSH 에이전트 사용, `~/.ssh/config.local` 불러오기 |
| 1Password | [`dot_config/1Password/ssh/agent.toml`](dot_config/1Password/ssh/agent.toml), [`dot_1password/symlink_agent.sock.tmpl`](dot_1password/symlink_agent.sock.tmpl) | 1Password로 되돌릴 때 쓰는 설정. SSH 에이전트가 쓸 계정, 에이전트 소켓을 `~/.1password/agent.sock`으로 연결 |
| gh | [`dot_config/private_gh/private_config.yml`](dot_config/private_gh/private_config.yml) | git 프로토콜은 https, alias `co`=pr checkout |
| mise | [`dot_config/mise/config.toml`](dot_config/mise/config.toml) | node, java, python, bun, yarn, pnpm 버전 |
| VS Code | [`dot_config/vscode/settings.json`](dot_config/vscode/settings.json) | 저장할 때 Prettier로 포맷, 탭 2칸, Fluent OLED 테마, AI 기능 끄기 |
| 폰트 | [`Library/Fonts/`](Library/Fonts) | JetBrainsMono Hangul Nerd Font, Freesentation. SUIT·SUITE는 Homebrew cask로 설치 |
| lazygit | [`dot_config/lazygit/config.yml`](dot_config/lazygit/config.yml) | Nerd Font 3 아이콘, 마우스 끄기, 편집기는 VS Code |
| starship | [`dot_config/starship.toml`](dot_config/starship.toml) | 프롬프트 화살표 모양 |
| just | [`dot_config/just/justfile`](dot_config/just/justfile) | 전역 레시피 |
| vim | [`dot_vimrc`](dot_vimrc) | 줄 번호, 들여쓰기, 인코딩 |
| 기기별 설정 | [`create_private_dot_zshrc.local`](create_private_dot_zshrc.local), [`dot_ssh/create_private_config.local`](dot_ssh/create_private_config.local) | `~/.zshrc.local`, `~/.ssh/config.local`. 처음 한 번만 만들고 덮어쓰지 않는다 |

</details>
