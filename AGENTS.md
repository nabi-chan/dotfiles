# PROJECT KNOWLEDGE BASE

**Updated:** 2026-10-22
**Branch:** main

## OVERVIEW

chezmoi source repo for macOS (Apple Silicon) dotfiles. Core stack is chezmoi templates, zsh/mise/just configs, agent CLI setup (Claude Code, Codex, OpenCode, Antigravity), local app configs, and checked-in font assets. The GitHub repo is public.

## STRUCTURE

```text
./
|-- .chezmoidata/shell.yaml      # zsh aliases, env, PATH entries, zplug plugin data
|-- .chezmoidata/skills.yaml     # skills CLI version + global agent skill deps
|-- .chezmoidata/{claude,opencode,mcp}.yaml # Claude/OpenCode settings keys, shared MCP servers
|-- .chezmoiscripts/             # run_onchange_after_* bootstrap scripts (see SCRIPTS)
|-- dot_zprofile.tmpl            # brew shellenv, mise shims, environment exports
|-- dot_zshrc.tmpl               # zplug, PATH, aliases, ~/.zshrc.local override (last)
|-- dot_config/agent/AGENTS.md   # shared agent rules (single source; tools symlink here)
|-- dot_config/{mise,just}/      # tool versions and global just recipes
|-- dot_homebrew/Brewfile        # curated brew/cask/mas packages (refresh via `brewfile-backup` skill)
|-- dot_*/                       # rendered home-directory dotfiles and private app configs
|-- Library/Application Support/ # app config copied into macOS support paths
|-- workspaces/                  # per-workspace AGENTS.md (+ CLAUDE.md symlink)
|-- .agents/, .claude/skills/    # repo-local skills (pnpm dlx skills project scope)
`-- .system-fonts/               # tracked binary font assets; installed by script
```

## SCRIPTS

Run in name order after files are applied. Each re-runs only when its rendered content changes.

| Script | Trigger | Does |
|--------|---------|------|
| `10-brew-bundle` | Brewfile hash | `brew bundle install --no-upgrade` (installs Homebrew first via the official script if missing) |
| `20-mise-install` | `dot_config/mise/config.toml` hash | `mise install --yes` |
| `30-install-fonts` | `.system-fonts` file list | copies missing fonts to `~/Library/Fonts` (`cp -n`) |
| `40-install-agent-skills` | `.chezmoidata/skills.yaml` | `pnpm dlx skills@<skills_cli_version> add -g` per source |

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Shell aliases/env/PATH | `.chezmoidata/shell.yaml` | Source of template data for zsh files. |
| zsh startup behavior | `dot_zprofile.tmpl`, `dot_zshrc.tmpl` | mise: shims in zprofile, full activate via zplug `plugins/mise` in zshrc. `typeset -U path` dedupes PATH. |
| Tool versions | `dot_config/mise/config.toml` | Languages, package managers, CLIs, agent CLIs, MCP CLIs. |
| Packages | `dot_homebrew/Brewfile` | Curated (no library deps). Refresh with the repo-local `brewfile-backup` skill, not a raw `brew bundle dump`. |
| Global recipes | `dot_config/just/justfile` | Utility/macOS admin tasks, not test/lint. |
| Git defaults/ignore | `dot_gitconfig`, `dot_gitignore` | `main`, signed commits/tags, `gh` credential helper (resolved from PATH), global agent-dir ignores. |
| Claude Code settings | `.chezmoidata/claude.yaml`, `dot_claude/modify_settings.json` | modify-template overwrites only top-level keys listed in `claude_settings`; Orca-owned `hooks`/`statusLine` and other keys are preserved. After `/plugin` installs, add the plugin to `claude_settings.enabledPlugins` (`re-add` does not work). |
| MCP servers | `.chezmoidata/mcp.yaml`, `.chezmoitemplates/mcp-servers.json` | `mcp_servers` (stdio `command`/`args`, or remote `url`: Claude `type: http`, OpenCode `remote`, Codex/Antigravity `url`) go to all four tools (`modify_private_dot_claude.json` sets only `mcpServers` in `~/.claude.json`); `codex_mcp_servers` are Codex-only, `opencode_mcp_servers` are OpenCode-only, `antigravity_mcp_servers` are Antigravity-only. Claude gets context7 from its plugin. REA is registered here as `rea mcp` (mise `npm:rea-agents`, skill via `skills.yaml`); do not run `rea setup` (templates overwrite it, skill dir is a symlink). `rea doctor` reporting `stale` is expected because it wants a versioned absolute path. Its Ghidra provider is the `ghidra` brew formula, found via `GHIDRA_INSTALL_DIR` in `shell.yaml`. korean-law (법제처 Open API) runs locally as `korean-law-mcp` (mise `npm:korean-law-mcp`, skill via `skills.yaml`) and reads its key from `LAW_OC` in `~/.zshrc.local`, never the repo; Codex forwards it via `env_vars`. agent-desktop (accessibility-tree computer use, replaced `computer-use-mcp`) is registered as `agent-desktop mcp` (mise `npm:agent-desktop`, skill via `skills.yaml`); macOS Accessibility goes to the launching app (terminal/Orca), plus the binary if System Settings lists it. mise's npm backend skips its postinstall, so the Node-launcher notice (~125 ms per call) is expected. Orca's own `orca-computer-use` skill stays. |
| Codex config | `dot_codex/modify_private_config.toml`, `dot_codex/rules/claude.rules.tmpl` | modify-template sets only `mcp_servers` and `sandbox_workspace_write.writable_roots` (mirrors Claude `additionalDirectories`); other keys stay Codex-owned. Exec rules are generated from Claude `permissions` (`Bash(...)` allow/ask/deny → allow/prompt/forbidden). |
| OpenCode config | `.chezmoidata/opencode.yaml`, `dot_config/opencode/modify_opencode.jsonc` | modify-template overwrites top-level keys in `opencode_settings`, generates `mcp` and `permission` (`Bash(cmd:*)` → `bash` `"cmd *"`, `additionalDirectories` → `external_directory`), and only appends missing `opencode_plugins` entries so Orca's `file://` plugins stay. `superpowers` is installed as the official plugin for its bootstrap hook. `tui.json`, `plugins/`, `package.json` are app/Orca-owned. EXAONE is a v2-schema `providers.exaone` entry (OpenAI-compatible) reading `EXAONE_API_KEY` from `~/.zshrc.local`, never the repo; `omlx` still uses the deprecated v1 `provider` key. |
| Antigravity config | `dot_gemini/config/` | Antigravity CLI (`agy`, installed via mise). `modify_mcp_config.json` sets only `mcpServers` in `~/.gemini/config/mcp_config.json`; `skills.json.tmpl` registers `~/.agents/skills` (not scanned on its own) as an absolute path, since `agy` rejects `~/` paths there despite its docs. `hooks.json`, `~/.gemini/settings.json` (Orca hooks), `~/.gemini/antigravity-cli/settings.json` (model, trusted workspaces), and OAuth files are app/Orca-owned. |
| Agent persona/rules (all tools) | `dot_config/agent/AGENTS.md` | Single source for Claude Code, Codex, OpenCode, and Antigravity; all four tool paths (Antigravity: `~/.gemini/config/AGENTS.md`) are symlinks to it. Do not repurpose as repo docs. |
| Agent skills | `.chezmoidata/skills.yaml` | External skill deps installed with `--agent universal` into `~/.agents/skills` (read directly by Codex, OpenCode, Cursor, Gemini CLI, etc.; OpenCode also reads `~/.claude/skills`); `claude-code` is added only to get `~/.claude/skills` symlinks. Skills shipped as Claude plugins omit `claude-code` from `agents` and are enabled in `.chezmoidata/claude.yaml` instead. |
| Repo-local skills | `.agents/skills/`, `skills-lock.json` | Project-scope `pnpm dlx skills add` (e.g. `better-chezmoi`) plus hand-written `brewfile-backup` (not in the lock); `.claude/skills/*` are symlinks. Restore with `pnpm dlx skills experimental_install`. |
| Hand-written global skills | `dot_agents/skills/<name>/`, `dot_claude/skills/symlink_<name>` | Skills authored here (no upstream source, e.g. `project-template`) are applied to `~/.agents/skills/<name>`; Claude gets a relative symlink (`../../.agents/skills/<name>`) like the skills CLI makes. |
| Private app configs | `dot_omlx/`, `dot_config/*private*` | Treat as sensitive even if tracked. `dot_omlx/modify_private_settings.json` embeds the managed keys inline; app-added keys (`usage`, `ui.dashboard_layout`, new defaults) stay app-owned. `model_settings.json` is a plain snapshot (refresh with `chezmoi re-add`). |
| Fonts | `.system-fonts/` | Binary assets; avoid text search/line-count assumptions. |

## CONVENTIONS

- Edit chezmoi source names (`dot_zshrc.tmpl`, `dot_config/...`), not rendered home paths.
- `.chezmoiignore` excludes `*.local`; use that suffix for machine-local files (`~/.zshrc.local`, `~/.ssh/config.local`, `dot_config/dbhub/config.local.toml`, optional and included only when present). Exception: `~/.ssh/config.local` is un-ignored and seeded once by `dot_ssh/create_private_config.local`.
- zsh templates use chezmoi Go-template ranges over `.environment`, `.paths`, `.aliases`, `.ghostty_aliases`, and `.zplug_plugins`.
- No CI/test/lint pipeline; verify with `chezmoi diff`, `chezmoi execute-template`, `bash -n`/`zsh -n`, and targeted CLI runs.
- Tool-side rule paths are chezmoi `symlink_*` sources; edit the real file under `dot_config/agent/` only.
- Skills from other repos are not vendored. Add/remove them in `.chezmoidata/skills.yaml`; prefer a Claude plugin over linking the skill to `claude-code` when one exists. Only hand-written global skills with no upstream live in `dot_agents/skills/`.
- App-owned configs that apps rewrite constantly (CodexBar, OrbStack, Docker `config.json`; Codex `config.toml`/`~/.claude.json`/OpenCode `opencode.jsonc`/Antigravity `mcp_config.json`/omlx `settings.json` only partially via modify-templates) are intentionally not managed.

## ANTI-PATTERNS (THIS PROJECT)

- Do not paste private tokens/keys from tracked private config files into reports or generated docs; the repo is public.
- Do not rewrite `dot_config/agent/AGENTS.md` into generic project docs; it changes the global behavior of all agent CLIs after chezmoi apply.
- Do not run an unscoped `chezmoi apply` casually; check `chezmoi status`/`chezmoi diff` and apply named targets.
- Do not treat font files as text; grep/line-count output on `.ttf` is noise.

## UNIQUE STYLES

- Korean response/persona rules in `dot_config/agent/AGENTS.md` intentionally address the user as `은솔` and the assistant as `이로하`.
- Shell setup centers on mise, Homebrew, zplug, starship, Bun/PNPM, Android SDK paths, and 1Password SSH agent.

## COMMANDS

```bash
chezmoi status
chezmoi diff --exclude=scripts
chezmoi apply --dry-run --verbose
just --justfile dot_config/just/justfile --list
pnpm dlx skills list -g
```

## NOTES

- `dot_omlx/modify_private_settings.json` holds local-only omlx keys in plaintext by choice; summarize presence, not values.
