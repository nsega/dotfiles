# Dotfiles

Personal configuration files for macOS (Apple Silicon), optimized for DevOps and cloud engineering workflows.

## Contents

- **`.zshrc`** - Zsh shell configuration with Oh My Zsh framework
- **`zsh/zshenv`** - Linked to `~/.zshenv`, which every zsh reads (scripts too). Lean 4's toolchain (`lean`, `lake`, `elan`) comes from [elan](https://github.com/leanprover/elan), and this file puts `~/.elan/bin` on PATH when it exists
- **`.tmux.conf`** - Tmux terminal multiplexer configuration (being replaced by herdr)
- **`ghostty/config`** - Ghostty terminal emulator configuration (tmux alternative)
- **`herdr/config.toml`** - Herdr agent multiplexer configuration (tmux replacement for Claude Code workflows)
- **`herdr/MIGRATION.md`** - tmux → herdr migration plan and learning guide
- **`claude/`** - Claude Code user-level configuration (skills and hooks linked into `~/.claude/`, `CLAUDE.md` imported, `settings.json` kept as a reference)
- **`.claude/`** - Claude Code project-level configuration for this repository (Entire hooks, `/adr` skill)
- **`Makefile`** - Symlink installer (`make` for zsh/tmux/ghostty/herdr, `make <name>` for individual configs, `make claude` for Claude Code)
- **`docs/adr/`** - Architecture Decision Records (e.g. [ADR 0001](docs/adr/0001-dotfiles-symlink-management.md): Makefile symlinks vs. Stow/chezmoi)
- **`.env.tpl`** - 1Password secret references (safe to commit, no actual secrets)
- **`.gitignore`** - Git ignore rules

## Features

### Zsh Configuration

- **Framework**: Oh My Zsh with `robbyrussell` theme
- **Version Managers**: rbenv, pyenv, direnv
- **Node.js**: Volta (primary), npm-global
- **Python**: pixi, micromamba (conda environments via `.conda_config`)
- **Plugins**: git, brew, gem, aws, docker, golang, tmux, kubectl, kubetail, kube-ps1, terraform
- **Cloud Tools**: Google Cloud SDK, AWS CLI
- **Kubernetes**: kubectl, stern, kube-ps1 for context display in prompt
- **Developer Tools**:
  - GitHub CLI (gh) with interactive PR checkout via peco
  - Peco for interactive filtering and selection
  - GHQ for repository management
  - Hub for GitHub operations
- **Custom Aliases**:
  - `p`: Navigate to projects using ghq + peco
  - `b`: Browse GitHub repository using hub + peco
  - `v`: Open project in VS Code using ghq + peco
  - `c`: Open project in Cursor using ghq + peco
  - `ge`: Open Emacs in Ghostty
  - `C`: Pipe output to clipboard (pbcopy)
  - Safety aliases: `rm -i`, `cp -i`, `mv -i`, `mkdir -p`
- **Enhanced Features**:
  - Syntax highlighting and autosuggestions
  - 1M entry command history with deduplication and timestamp
  - Case-insensitive completion matching
  - Auto-cd by directory name
  - Japanese file name support
  - Emacs-style keybindings
  - Docker CLI completions

### Tmux Configuration

- **Prefix**: `Ctrl-T` (instead of default Ctrl-B)
- **Default Shell**: Zsh
- **Terminal**: tmux-256color with true color and italic support
- **Mouse Support**: Enabled with scroll wheel
- **Clipboard**: Native macOS integration via `pbcopy` (no `reattach-to-user-namespace` needed)
- **Key Bindings**:
  - `Ctrl-T`: Next window
  - `Ctrl-T v`: Vertical split (preserves current path)
  - `Ctrl-T h`: Horizontal split (preserves current path)
  - `Shift+Arrow`: Navigate between panes
  - `Ctrl-T r`: Reload config
  - `Ctrl-T Ctrl-C`: Copy buffer to clipboard
  - `Ctrl-T Ctrl-V`: Paste from clipboard
- **History**: 1,000,000 lines
- **Performance**: Zero escape delay (`escape-time 0`), focus events enabled
- **Status Bar**: Green background, session/window/host info in title
- **Plugins** (via TPM):
  - tmux-resurrect (session save/restore)
  - tmux-continuum (auto-save every 15 min, auto-restore on start)

### Ghostty Configuration

Modern GPU-accelerated terminal emulator with native multiplexing (alternative to tmux):

- **Default Shell**: Zsh with native shell integration
- **Clipboard**: Native integration (read/write allowed, trailing spaces trimmed)
- **Key Bindings**:
  - **Split Navigation**: `Shift+Arrow Keys` to move between splits
  - All `Ctrl+T` chord keybindings are commented out (available to re-enable if needed)
- **Scrollback**: 1,000,000 lines
- **Terminal**: 256 color support (xterm-256color)
- **Font**: Monaco, 12pt (ligatures disabled)
- **Theme**: Dark+ with 95% background opacity
- **Session**: Window state saved/restored on restart (`window-save-state = always`)
- **Safety**: Confirm before closing surfaces with running processes
- **Layout**: 4px window padding, white split divider, inherits working directory
- **Features**: GPU-accelerated rendering, native split panes, auto-update checks

### Herdr Configuration

[Herdr](https://herdr.dev) is an agent multiplexer — a tmux replacement with built-in awareness of AI coding agent states (Claude Code, Codex, etc.). It runs inside Ghostty. See `herdr/MIGRATION.md` for the migration plan.

- **Prefix**: `Ctrl+T` (matching tmux muscle memory); other bindings follow herdr defaults
- **Key Bindings**:
  - `Ctrl+T v`: Split right / `Ctrl+T -`: Split below
  - `Ctrl+T h/j/k/l`: Navigate between panes / `Ctrl+T o`: Last pane (custom)
  - `Ctrl+T n` / `Ctrl+T p` / `Ctrl+T 1..9`: Next / previous / jump to tab
  - `Ctrl+T ↑/↓` and `Ctrl+T Shift+1..9`: Switch workspaces (custom)
  - `Ctrl+T ,` / `Ctrl+T .`: Previous / next agent (custom)
  - `Ctrl+T a`: New Claude Code pane in current directory (custom)
  - `Ctrl+T ?`: Show all keybindings
- **Agent Sidebar**: Rolls up every agent to 🔴 blocked / 🟡 working / 🔵 done / 🟢 idle; agent labels also shown on pane borders
- **Session Persistence**: Background server keeps panes alive on detach; Claude Code sessions restore natively after server restarts (replaces tmux-resurrect/continuum)
- **Notifications**: Agent finished / needs-input notifications via macOS Notification Center (`delivery = "system"`), plus sound
- **Theme**: Catppuccin

### Claude Code Configuration

User-level Claude Code config lives in `claude/`. `~/.claude/` itself belongs to Claude Code, herdr and you (sessions, auth, plugins, memory, `settings.json`, other skills and hooks), so `make claude` only adds to it and never moves or replaces your `settings.json`, `CLAUDE.md`, `skills/` or `hooks/`:

- **Skills and hooks** are linked one entry at a time: `~/.claude/skills/op-secret -> <repo>/claude/skills/op-secret`, `~/.claude/hooks/notify.sh -> <repo>/claude/hooks/notify.sh`, and so on. Your other skills and hooks (for example herdr's `herdr-agent-state.sh`) stay where they are.
- **`CLAUDE.md`** is not linked. `make claude` appends one import line, `@~/src/github.com/nsega/dotfiles/claude/CLAUDE.md` (the path follows wherever the repo is cloned), to your real `~/.claude/CLAUDE.md`, creating the file if needed. Running it again adds nothing.
- **`settings.json`** is not linked or written at all. `claude/settings.json` is a reference copy: run `make claude-settings-diff` (read-only, needs `jq`) to see how your `~/.claude/settings.json` differs, then merge the entries you want by hand.
- If a real file or directory already sits where a skill or hook link goes, it is moved to `<name>.backup.YYYYmmddHHMMSS` first. Backups are never overwritten or nested.
- If `~/.claude/skills`, `~/.claude/hooks` or `~/.claude/CLAUDE.md` is itself a symlink, `make claude` stops with an error instead of writing through it.
- `make unlink` removes only the skill and hook links that point into this repo. It leaves backups and the import line in place (delete that line by hand to stop importing).

Write-through boundary: the skill directories and hook scripts are the only links from `~/.claude/` into this repo, so editing them edits tracked files here, which is intended. Everything Claude Code, herdr or you write anywhere else under `~/.claude/` (settings changes, `herdr integration install claude`, new skills, memory edits) lands in real files outside the repo.

- **`claude/settings.json`** - Reference global settings:
  - *Permissions*: read-only git/kubectl/terraform/aws commands pre-approved; `git push` / `kubectl apply|delete` / `terraform apply|destroy` always ask; reading the 1Password secret cache, `op read` and `kubectl get secret(s)` denied
  - *Hooks*: `Notification` → macOS Notification Center (`hooks/notify.sh`); `PostToolUse` on Edit/Write → gitleaks secret scan at edit time (`hooks/secret-scan.sh`)
  - *Limit of the Secret deny*: Claude Code matches these rules by command prefix. `Bash(kubectl get secret:*)` and `Bash(kubectl get secrets:*)` only catch the resource name directly after `get`. A form with flags first, such as `kubectl get -n x secret y` or `kubectl get -o yaml secret y`, does not match the deny but does match the `Bash(kubectl get:*)` allow, so it runs without a prompt. Treat the deny as a guard against the common form, not a boundary; RBAC that withholds `get secrets` from your everyday contexts is the real control.
- **`claude/CLAUDE.md`** - Additions imported into your global memory: Japanese replies / English code and commits, macOS (Apple Silicon) environment, always verify kubectl/terraform context before mutating, 1Password secret rules
- **`claude/skills/`** - Custom slash commands available in every project:
  - `/op-secret` - add a new secret via the 1Password `.env.tpl` workflow
  - `/dotfiles-reload` - detect changed dotfiles and reload (or explain how to reload) each one
- **`.claude/skills/adr/`** (project scope) - `/adr` creates a new Architecture Decision Record in `docs/adr/` following the existing format
- **`.claude/settings.json`** (project scope) - Entire session-tracking hooks for this repository

## Secret Management

Secrets are managed via **1Password CLI** (`op`) using a template-based approach with caching:

- `.env.tpl` contains `op://` references (no actual secrets) -- safe to commit
- At shell startup, `op inject` resolves references and caches the result to `~/.cache/op_env_cache`
- Cache auto-refreshes every 24 hours -- Touch ID is only prompted once per day
- Cache is created with `umask 077` (owner-only permissions) and persists across shell sessions
- Run `op-reload` to manually refresh secrets at any time

### Adding a new secret

1. Store the secret in 1Password (vault: `Private`, account: `my.1password.com`)
2. Add a line to `.env.tpl`:
   ```
   export MY_SECRET={{ op://Private/item-name/password }}
   ```
3. Refresh secrets: `op-reload` (or `source ~/.zshrc` after cache expires)

### Finding 1Password item paths

```bash
op item list --account=my.1password.com | grep -i <keyword>
op item get "<item-name>" --account=my.1password.com
```

## Pre-commit Hooks

- **gitleaks** scans staged changes for accidental secret commits
- Install: `brew install gitleaks`

## Requirements

### Core Dependencies

- macOS (optimized for Apple Silicon)
- [Homebrew](https://brew.sh/)
- [Oh My Zsh](https://ohmyz.sh/)
- Zsh (default shell on macOS)

### Recommended Packages

```bash
# Terminal emulator and multiplexer
brew install ghostty              # Modern GPU-accelerated terminal (tmux alternative)
brew install herdr                # Agent multiplexer (tmux replacement, https://herdr.dev)
brew install tmux                 # Traditional terminal multiplexer (legacy)
brew install peco

# Version managers
brew install rbenv
brew install pyenv
brew install direnv
brew install pixi

# Node.js (Volta)
curl https://get.volta.sh | bash

# Git and GitHub tools
brew install ghq
brew install hub

# Kubernetes tools
brew install stern
brew install kube-ps1

# Programming languages
brew install go
brew install openjdk

# Database clients
brew install postgresql@17
brew install mysql-client

# GNU utilities
brew install gnu-sed
brew install coreutils

# Secret management
brew install --cask 1password-cli
brew install gitleaks

# Google Cloud SDK (via Cask)
brew install --cask google-cloud-sdk
```

### Zsh Plugins

```bash
# Zsh syntax highlighting
brew install zsh-syntax-highlighting

# Zsh autosuggestions
brew install zsh-autosuggestions
```

## Installation

1. Clone this repository:
```bash
git clone https://github.com/nsega/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

2. Backup existing configurations (if any):
```bash
mv ~/.zshrc ~/.zshrc.backup
mv ~/.tmux.conf ~/.tmux.conf.backup
```

3. Create symlinks via the Makefile (existing regular files are backed up to `<name>.backup` first):
```bash
make            # link zsh, tmux, ghostty and herdr (default)

# Or link configs individually:
make zsh        # .zshrc and zsh/zshenv (stops if a real ~/.zshenv exists)
make tmux       # .tmux.conf
make ghostty    # ghostty/config
make herdr      # herdr/config.toml

# Claude Code is opt-in (see "Claude Code Configuration"):
make claude                # link skills and hooks, import claude/CLAUDE.md
make claude-settings-diff  # compare ~/.claude/settings.json with claude/settings.json

make unlink     # remove all symlinks created by the Makefile
make help       # show available targets
```

Equivalent manual commands, if you prefer:
```bash
ln -s ~/dotfiles/.zshrc ~/.zshrc
ln -s ~/dotfiles/zsh/zshenv ~/.zshenv
ln -s ~/dotfiles/.tmux.conf ~/.tmux.conf
mkdir -p ~/.config/ghostty && ln -sf ~/dotfiles/ghostty/config ~/.config/ghostty/config
mkdir -p ~/.config/herdr && ln -sf ~/dotfiles/herdr/config.toml ~/.config/herdr/config.toml
```

4. Install Oh My Zsh (if not already installed):
```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

5. Install required dependencies (see Requirements section)

6. Reload your shell:
```bash
source ~/.zshrc
```

## Usage

### Zsh Features

**Interactive PR Checkout:**
- Press `Ctrl-G Ctrl-P` to interactively select and checkout a GitHub pull request using peco

**Project Navigation:**
- Use `p` alias to navigate to projects managed by ghq (uses peco for selection)
- Use `b` alias to browse GitHub repositories in your browser
- Use `v` alias to open projects in VS Code
- Use `c` alias to open projects in Cursor

**Kubernetes Context:**
- Current kubectl context displayed in prompt via kube-ps1

**Other Shortcuts:**
- `Ctrl-R`: History search with pattern matching
- `| C`: Pipe command output to clipboard
- Tab completion works case-insensitively

### Tmux Commands

**Basic Operations:**
- Start tmux: `tmux`
- New session: `tmux new -s <name>`
- Attach session: `tmux attach -t <name>`
- List sessions: `tmux ls`

**Window Management:**
- `Ctrl-T c`: Create new window
- `Ctrl-T`: Next window
- `Ctrl-T n`: Next window
- `Ctrl-T p`: Previous window

**Pane Management:**
- `Ctrl-T v`: Vertical split (opens in current directory)
- `Ctrl-T h`: Horizontal split (opens in current directory)
- `Shift+Arrow`: Navigate between panes

**Clipboard:**
- `Ctrl-T Ctrl-C`: Copy tmux buffer to system clipboard
- `Ctrl-T Ctrl-V`: Paste from system clipboard

**Configuration:**
- `Ctrl-T r`: Reload tmux config

### Herdr Commands

**Basic Operations:**
- Start / re-attach: `herdr` (background server starts automatically)
- Detach: `Ctrl+T q` (server and agents keep running)
- List sessions: `herdr session list`
- Attach named session: `herdr session attach <name>`
- Remote: `herdr --remote ssh://user@server`

**Claude Code Integration:**
- Install once: `herdr integration install claude` (enables native session restore and state reporting)
- `Ctrl+T a`: Open a new Claude Code pane in the current directory
- Sidebar (`Ctrl+T b`) shows each agent's state: 🔴 blocked / 🟡 working / 🔵 done / 🟢 idle
- `Ctrl+T ,` / `Ctrl+T .` jump between agents
- Create Git worktrees from the sidebar to run agents in parallel on one repo

**Configuration:**
- `Ctrl+T Shift+R` or `herdr server reload-config`: Reload config
- `herdr --default-config`: Show all defaults
- See `herdr/MIGRATION.md` for the full tmux → herdr keybinding map and learning plan

### Ghostty Usage

**Getting Started:**
- Launch Ghostty from Applications or via `ghostty` command
- Configuration loads automatically from `~/.config/ghostty/config`

**Split Navigation:**
- `Shift+Arrow Keys`: Navigate between splits
- Mouse click to focus a split

**Configuration:**
- Edit `~/dotfiles/ghostty/config` to customize settings
- Ctrl+T chord keybindings are commented out but can be re-enabled as needed

**Benefits over tmux:**
- GPU-accelerated rendering for better performance
- Native split panes without separate multiplexer process
- Direct clipboard integration without additional tools
- Session restoration on restart

## Configuration Details

### Environment Variables

The `.zshrc` configures the following environment variables:

- **GOPATH**: Set to `$HOME`
- **GOROOT**: Points to Homebrew Go installation
- **GOMODCACHE**: Set to `$GOPATH/pkg/mod`
- **GOTOOLCHAIN**: Set to `auto`
- **VOLTA_HOME**: Set to `$HOME/.volta`
- **CLOUDSDK_PYTHON**: Uses pyenv Python 3
- **GPG_TTY**: Configured for GPG signing
- **EDITOR**: Set to `/usr/bin/vi`
- **LANG**: Set to `en_US.UTF-8`

### Zsh Settings

- **History**: 1,000,000 entries with timestamp format `mm/dd/yyyy`
- **Oh My Zsh Updates**: Every 13 days
- **Completion**: Waiting dots enabled, case-insensitive matching
- **Behavior**: Auto-cd, auto-pushd, share history across sessions

### Paths

The configuration adds the following to PATH:
- `/opt/homebrew/bin` and `/opt/homebrew/sbin`
- `/opt/homebrew/opt/openjdk/bin` (Java)
- `/opt/homebrew/opt/openjdk@11/bin` (Java 11)
- `/opt/homebrew/opt/postgresql@17/bin` (PostgreSQL)
- `/opt/homebrew/opt/mysql-client/bin` (MySQL)
- `/opt/homebrew/opt/gnu-sed/libexec/gnubin` (GNU sed)
- `/opt/homebrew/opt/coreutils/libexec/gnubin` (GNU coreutils)
- `$HOME/.krew/bin` (kubectl plugins)
- `$HOME/.volta/bin` (Volta / Node.js)
- `$HOME/.pixi/bin` (pixi)
- `$HOME/.npm-global/bin` (npm global packages)
- `$HOME/.pyenv/shims/python` (Python)
- `$HOME/.elan/bin` (Lean 4 via elan; set in `zsh/zshenv`, not `.zshrc`)

## Customization

Feel free to fork and customize these configurations for your own needs:

- Modify the theme in `.zshrc` by changing `ZSH_THEME`
- Add/remove Oh My Zsh plugins in the `plugins` array
- Adjust tmux prefix key in `.tmux.conf`
- Customize Ghostty appearance and behavior in `ghostty/config`:
  - Change `font-family` and `font-size` for different fonts
  - Modify `theme` for different color schemes
  - Adjust keybindings to match your workflow
  - Configure `background-opacity` for transparency effects
- Add your own aliases and functions to `.zshrc`
- Add secrets to `.env.tpl` using 1Password `op://` references

## License

Personal configuration files - use at your own discretion.

## Author

nsega
