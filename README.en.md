# `nabi-chan/dotfiles`

macOS development environment settings, managed with [chezmoi](https://www.chezmoi.io).

[한국어](README.md) | English

## Getting started

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply nabi-chan/dotfiles
```

## [`.chezmoiscripts/`](./.chezmoiscripts)

<details class="orca-details">
<summary>Script order</summary>

| Script | What it does |
|---|---|
| [`00-install-homebrew`](.chezmoiscripts/run_once_before_00-install-homebrew.sh.tmpl) | Installs Homebrew if it is missing |
| [`01-enable-touch-id-sudo`](.chezmoiscripts/run_once_before_01-enable-touch-id-sudo.sh.tmpl) | Adds Touch ID authentication to `/etc/pam.d/sudo_local` |
| [`02-install-rosetta`](.chezmoiscripts/run_once_before_02-install-rosetta.sh.tmpl) | Installs Rosetta 2 if it is missing (for Intel-only apps) |
| [`10-brew-bundle`](.chezmoiscripts/run_onchange_after_10-brew-bundle.sh.tmpl) | Installs Brewfile packages (installed ones are not upgraded) |
| [`20-mise-install`](.chezmoiscripts/run_onchange_after_20-mise-install.sh.tmpl) | Installs language runtimes and package managers with mise |
| [`30-install-agent-skills`](.chezmoiscripts/run_onchange_after_30-install-agent-skills.sh.tmpl) | Installs agent skills and removes skills not on the list |
| [`35-install-agent-plugins`](.chezmoiscripts/run_onchange_after_35-install-agent-plugins.sh.tmpl) | Installs plugins in Claude Code and Codex (installed ones are left alone) |
| [`40-apply-agent-mcp`](.chezmoiscripts/run_onchange_after_40-apply-agent-mcp.sh.tmpl) | Registers MCP servers in Claude Code and Codex |
| [`50-macos-defaults`](.chezmoiscripts/run_onchange_after_50-macos-defaults.sh.tmpl) | Writes macOS settings, then restarts Dock, Finder and the menu bar |
| [`55-exclude-from-spotlight-timemachine`](.chezmoiscripts/run_after_55-exclude-from-spotlight-timemachine.sh.tmpl) | Excludes AI tool and cache folders from Spotlight and Time Machine (runs every time, but skips sudo when already applied) |
| [`60-app-defaults`](.chezmoiscripts/run_onchange_after_60-app-defaults.sh.tmpl) | Writes app settings |
| [`70-check-setapp-apps`](.chezmoiscripts/run_after_70-check-setapp-apps.sh.tmpl) | Lists Setapp apps that are not installed yet |

</details>

## What gets configured

<details class="orca-details">
<summary>Homebrew packages</summary>

Source: [`dot_homebrew/Brewfile`](dot_homebrew/Brewfile). Removing a package from the Brewfile does not uninstall it.

| Kind | Packages |
|---|---|
| formula | bat, chezmoi, doggo, eza, fd, gh, just, lazygit, mas, mise, mole, pi-coding-agent, ripgrep, starship, uv, yq, zplug |
| cask | 1Password, Antigravity CLI, Claude, Claude Code, Codex, CodexBar, Figma, SUIT and SUITE fonts, Google Chrome, Google Drive, Hancom Word, Orca, PDFCraft, rex, Setapp, Slack, Tailscale, UTM, Visual Studio Code, Windows App, Xcodes |
| App Store | 1Password for Safari, Keynote, Magnet, Microsoft Excel, PowerPoint and Word, Numbers, Pages, Refined GitHub, RunCatNeo, TestFlight, Bandizip, Unicorn, KakaoTalk |
| VS Code extensions | Prettier, chezmoi, Fluent OLED, JetBrains Keybindings, Makefile Tools, Material Icon Theme |
| uv tool | claude-swap |

</details>

<details class="orca-details">
<summary>Shell (zsh)</summary>

| Item | Source | Details |
|---|---|---|
| Environment variables | [`shell/env.yaml`](.chezmoidata/shell/env.yaml) | `BUN_INSTALL`, `PNPM_HOME`, `ANDROID_HOME`, `ZPLUG_HOME`, dotenv (loads `.env.local` without prompting), `HOMEBREW_NO_ENV_HINTS`, `SSH_AUTH_SOCK` (Bitwarden). Exported from `~/.zprofile` |
| PATH | [`shell/path.yaml`](.chezmoidata/shell/path.yaml) | pnpm, bun, `~/.local/bin`, Android SDK (tools, platform-tools). Prepended to PATH in `~/.zprofile` |
| `~/.zprofile` | [`dot_zprofile.tmpl`](dot_zprofile.tmpl) | Homebrew environment and the variables and PATH above |
| `~/.zshrc` | [`dot_zshrc.tmpl`](dot_zshrc.tmpl) | starship prompt, zplug plugins (gh, git, mise, dotenv, completion, autosuggestions, syntax highlighting, history substring search), `~/.zshrc.local` |
| Aliases | [`shell/alias.yaml`](.chezmoidata/shell/alias.yaml) | `lg`=lazygit, `j`=just, `jg`=just -g, `gpc`=gh pr create, `gpv`=gh pr view, `gpm`=merge the PR, then pull |
| Terminal-only aliases | [`shell/alias.yaml`](.chezmoidata/shell/alias.yaml) | `ls`=eza, `cat`=bat, `dig`=doggo. Not set in agent shells so command output keeps its usual format |

</details>

<details class="orca-details">
<summary>Agents (Claude Code, Codex, pi)</summary>

| Item | Source | Details |
|---|---|---|
| Global rules | [`dot_config/agent/AGENTS.md`](dot_config/agent/AGENTS.md) | `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` and `~/.pi/agent/AGENTS.md` are all symlinks to this file |
| Skills | [`agents/skill.yaml`](.chezmoidata/agents/skill.yaml) | anthropics/skills (frontend-design), morluto/rea, nextlevelbuilder/ui-ux-pro-max-skill, obra/superpowers, phuryn/pm-skills, stablyai/orca, uxjoseph/supanova-design-skill, vercel-labs/agent-desktop (agent-desktop, agent-desktop-macos), vercel-labs/skills (find-skills) |
| Plugins | [`agents/plugin.yaml`](.chezmoidata/agents/plugin.yaml) | mjmirza/app-store-compliance (Claude Code, Codex) |
| MCP | [`agents/mcp.yaml`](.chezmoidata/agents/mcp.yaml) | Cat House portal, Korean national law information (Ministry of Government Legislation) |
| pi models | [`dot_pi/agent/models.json`](dot_pi/agent/models.json) | Mac Studio oMLX (`nabi-macstudio:8000`) provider. The key is read from `OMLX_API_KEY` in `~/.zshrc.local` |
| Workspace rules | [`workspaces/`](workspaces) | `cat-house`, `personal` |

</details>

<details class="orca-details">
<summary>macOS settings</summary>

Source: [`.chezmoidata/macos/defaults.yaml`](.chezmoidata/macos/defaults.yaml)

| Area | Settings |
|---|---|
| Typing | auto-correct, auto-capitalization, double-space period, smart quotes and smart dashes off. Faster key repeat |
| Dock | auto-hide, icon size 42, automatic Spaces rearranging off |
| Finder | new windows open in the home folder, folders sorted first, path and status bars shown, list view, search the current folder, no extension change warning |
| .DS\_Store | not written to network or USB drives |
| Menu bar | clock shows seconds |
| Desktop | clicking the wallpaper does not move windows aside |
| Screenshots | no shadow on window captures |
| Trackpad | three-finger drag off |
| sudo | authenticate with Touch ID |
| Spotlight, Time Machine | excludes the AI tool and cache folders in [`exclusions.yaml`](.chezmoidata/macos/exclusions.yaml) (`~/Library/Caches`, `~/.claude`, `~/.codex`, ...). The terminal needs Full Disk Access |

</details>

<details class="orca-details">
<summary>App settings</summary>

Source: [`.chezmoidata/apps/`](.chezmoidata/apps)

| App | Settings |
|---|---|
| [Setapp](.chezmoidata/apps/setapp.yaml) | checks that CleanShot X and PixelSnap are installed |
| CleanShot X | capture shortcuts (area ⌘⇧3, window ⌘⇧4, all-in-one ⌘⇧5), hide desktop icons during capture, recording options (highlight clicks, show keystrokes, computer audio), GIF options, preview popup behavior |
| PixelSnap | units and ratio display, hidden menu bar icon |
| CodexBar | provider list ([`~/.config/codexbar/config.json`](dot_config/codexbar/private_config.json)), menu bar display, usage warnings and reset notifications, costs in KRW, rex as the terminal |
| RunCat | cat character, CPU, memory and storage in the menu bar |
| rex | dark theme, terminal font (JetBrainsMono Hangul Nerd Font), padding and cursor, tab and sidebar layout, restart the server if it stops, expose the server over Tailscale |

</details>

<details class="orca-details">
<summary>Other config files</summary>

| Item | Source | Details |
|---|---|---|
| git | [`dot_gitconfig`](dot_gitconfig), [`dot_config/git/executable_ssh-sign`](dot_config/git/executable_ssh-sign) | user info, commit and tag signing with a Bitwarden SSH key, default branch `main`, set upstream automatically on first push, global gitignore |
| ssh | [`dot_ssh/config`](dot_ssh/config) | uses the Bitwarden SSH agent, loads `~/.ssh/config.local` |
| 1Password | [`dot_config/1Password/ssh/agent.toml`](dot_config/1Password/ssh/agent.toml), [`dot_1password/symlink_agent.sock.tmpl`](dot_1password/symlink_agent.sock.tmpl) | kept for switching back to 1Password: accounts the SSH agent uses, agent socket linked at `~/.1password/agent.sock` |
| gh | [`dot_config/private_gh/private_config.yml`](dot_config/private_gh/private_config.yml) | https as the git protocol, alias `co`=pr checkout |
| mise | [`dot_config/mise/config.toml`](dot_config/mise/config.toml) | node, java, python, bun, yarn and pnpm versions |
| VS Code | [`dot_config/vscode/settings.json`](dot_config/vscode/settings.json) | format with Prettier on save, 2-space tabs, Fluent OLED theme, AI features off |
| Fonts | [`Library/Fonts/`](Library/Fonts) | JetBrainsMono Hangul Nerd Font, Freesentation. SUIT and SUITE are installed as Homebrew casks |
| lazygit | [`dot_config/lazygit/config.yml`](dot_config/lazygit/config.yml) | Nerd Fonts 3 icons, mouse off, VS Code as the editor |
| starship | [`dot_config/starship.toml`](dot_config/starship.toml) | prompt arrow style |
| just | [`dot_config/just/justfile`](dot_config/just/justfile) | global recipes |
| vim | [`dot_vimrc`](dot_vimrc) | line numbers, indentation, encodings |
| Machine-specific files | [`create_private_dot_zshrc.local`](create_private_dot_zshrc.local), [`dot_ssh/create_private_config.local`](dot_ssh/create_private_config.local) | `~/.zshrc.local`, `~/.ssh/config.local`. Created once and never overwritten |

</details>
