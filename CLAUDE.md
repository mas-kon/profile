# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

Linux profile setup repository: automated installation and configuration of a personalized
development environment (zsh, tmux, Neovim, modern CLI tools) with a single `curl | bash`
command. README and user-facing docs are in Russian; log messages and comments in the
scripts are in English.

Supported distributions: Debian/Ubuntu (+ Debian-family like Linux Mint, Kali, Pop), Fedora,
RHEL/Rocky/AlmaLinux. Architectures: x86_64 and aarch64.

## Repository Structure

- [profile.sh](profile.sh) — main installation script (~850 lines), two layers: system + user
- [profile.sh.old](profile.sh.old) — previous per-user version (interactive menu, `--min`/`--full`,
  nvm, everything under `$HOME`); kept for reference, not maintained
- [rename_host.sh](rename_host.sh) — hostname renaming utility
- [vimrc](vimrc) — Vim configuration (installed to `/usr/local/share/profile/vimrc`, symlinked to `~/.vimrc`)
- [postfix.txt](postfix.txt) — Postfix mail server configuration reference (manual setup)
- [README.md](README.md) — installation instructions + what gets installed
- [docs/plans/](docs/plans/) — implementation plans (e.g. the plan that created the original `profile.sh`)

## Installation Modes

```bash
# Default: system layer if not installed yet (marker file), then user layer
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh)

# User layer only (no packages, almost no network)
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --user

# (Re)install / update the system layer, then user layer
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --system

# Preview without installing
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --dry-run
```

Typical flow: run as the normal user (installs system layer + user layer), then run again as
root (`sudo -i`) — the marker makes it skip the system layer and only configure root's home.
`NODE_MAJOR` env var selects the NodeSource major version (default `26`).

Every real run writes a log file to `$HOME/profile_install_<TIMESTAMP>.log`; `--dry-run` writes
nothing (`log()`/`log_error()` only print when `DRY_RUN=1`). `start_log_capture()` tees all
stdout/stderr (incl. external command warnings, e.g. npm) into the file; `log()`/`log_error()`
then only print to avoid duplicates.

## Architecture of profile.sh

Script layout, in source order. There is no component menu: the system layer always installs
everything, the user layer always runs all its steps.

### Global setup (top of file)
- `set -euo pipefail`
- Settings: `NODE_MAJOR`, `SHARE_DIR` (`/usr/local/share/profile`), `SYSTEM_MARKER`
  (`$SHARE_DIR/.system-installed`), `COMMON_ZSH`, `SHARED_VIMRC`, `OMZ_DIR` (`/opt/oh-my-zsh`),
  `TMUX_DIR` (`/opt/tmux`), `VIMRC_URL`, `NVIM_CONFIG_REPO`
- `USER` fallback via `id -un`; `HOME` is forced to the real home from `getent passwd`
  (sudo may keep the caller's `HOME`, which would leave root-owned files in someone else's home)
- `SELF_CMD` — how hints tell the user to rerun the script: `$0` for a real file, the
  `bash <(curl …)` command otherwise (`$0` is `/dev/fd/N` under process substitution)
- Constants: `TIMESTAMP`, `LOG_FILE`; `WORKDIR` (per-run `mktemp -d` scratch dir, removed on EXIT)
- Architecture detection: `x86_64` / `aarch64` → `ARCH_DEB` (`amd64`/`arm64`),
  `ARCH_RPM`, `ARCH_NVIM`, `ARCH_GO` (goreleaser naming: `x86_64`/`arm64`), and
  `ARCH_TRIPLE` (rust triple prefix: `x86_64`/`aarch64`) — used for GitHub binary download URLs.

### Utilities
- `log()` / `log_error()` — print, and tee to `LOG_FILE` until `start_log_capture()` takes over
- `as_root` — runs a command directly as root, otherwise via `sudo`; **all privileged commands use it**
- `validate_github_api_response()` — validates GitHub API JSON responses
- `check_url_exists()` — HEAD-request a URL before downloading
- `backup_config()` — `cp -r <file> <file>.bak.<TIMESTAMP>`; backs up each target
  **at most once per run** (tracked in `_BACKED_UP` associative array)
- `root_git_sync <repo> <dir>` — shallow clone as root, or `pull --ff-only` if present; then
  makes the tree world-readable (`u=rwX,go=rX`)

### Distro abstraction
- `detect_distro()` — reads `/etc/os-release`, sets `DISTRO_FAMILY` (`debian` | `fedora` | `rhel`)
- `pkg_update()` / `pkg_install()` — apt (non-interactive, `--force-confdef/--force-confold`) or dnf
- `pkg_name()` — maps canonical package names to distro-specific ones
  (e.g. `dns-tools` → `dnsutils` on Debian, `bind-utils` on RPM; empty return = skip on this distro)
- `install_packages()` — bulk install; on failure retries package by package so one missing
  package does not block the rest

### Bootstrap
- `bootstrap_deps()` — installs missing `sudo`/`curl`/`jq`/`git`/`gpg` (as root, via sudo, or `su`
  when sudo is absent); errors out if a tool is still missing. Never touches groups or sudoers.
- `ensure_sudo()` — no-op for root; otherwise `sudo -v`, exits if sudo is unavailable.
  There is no NOPASSWD helper any more.

### System layer (`sys_*`) — once per machine, needs root/sudo
Each function returns non-zero on failure; `run_system_step` logs it, records it in
`SYSTEM_FAILED` and continues.

1. **sys_base_packages()** — EPEL on RPM; canonical package list through `pkg_name()`;
   groupinstall "Development Tools" on RPM; `gping` (warning only if unavailable)
2. **sys_lazygit()** — latest release via GitHub API, sha256 check, → `/usr/local/bin`
3. **sys_bottom()** — `.deb` / `.rpm` by `DISTRO_FAMILY`, tarball fallback on RPM
4. **sys_lazyssh()** — tarball via GitHub API, sha256 check, → `/usr/local/bin`
5. **sys_nvim()** — prebuilt tarball → `/opt/nvim-<version>`, symlink `/usr/local/bin/nvim`
6. **sys_nodejs()** — NodeSource repo set up by hand (key + sources + apt pin, or `.repo` on RPM),
   `pkg_install nodejs`, then global `tree-sitter-cli` via npm with `--allow-scripts`
7. **sys_uv()** — astral.sh installer downloaded to `WORKDIR` (not piped), `UV_INSTALL_DIR=/usr/local/bin`
8. **sys_oh_my_zsh()** — `root_git_sync` of oh-my-zsh + zsh-syntax-highlighting + zsh-autosuggestions → `/opt/oh-my-zsh`
9. **sys_tmux()** — `root_git_sync` of gpakosz/.tmux → `/opt/tmux`
10. **sys_shared_files()** — vimrc → `$SHARED_VIMRC`; generates `$COMMON_ZSH` (`ZSH`, theme/plugins
    defaults overridable from `~/.zshrc`, OMZ update disabled, per-user `ZSH_CACHE_DIR`
    (`~/.cache/oh-my-zsh`, because `$ZSH` is root-owned), PATH, aliases, bat/duf/lazygit/lazyssh
    conditionals, uv completions)

`system_layer()` runs the steps in this order and writes `SYSTEM_MARKER` **only if every step
succeeded**, so a partial install is retried on the next run.

### User layer (`user_*`) — per user, no packages
- `user_zshrc()` — replaces `~/.zshrc` with a stub that sources `$COMMON_ZSH` (old file backed up;
  skipped if the stub is already there)
- `user_vimrc()` — `~/.vimrc` → symlink to `$SHARED_VIMRC`
- `user_tmux()` — `~/.tmux.conf` → symlink into `$TMUX_DIR`; `~/.tmux.conf.local` stays per user
  (gpakosz parses it itself) and gets mouse, sessionist/resurrect/continuum, prefix Ctrl+a
- `user_nvim_config()` — clones/updates `mas-kon/nvim` → `~/.config/nvim` (per user because
  lazy.nvim writes `lazy-lock.json` there)
- `user_shell()` — `chsh` to zsh
- `user_leftovers_hint()` — logs old `~/.oh-my-zsh`, `~/.tmux`, `~/.nvm` that are no longer used

`user_layer()` refuses to run if the system layer files are missing, then runs all steps and
reports failed ones.

### CLI parsing and main flow
- `parse_args()` — `--help`, `--system`, `--user`, `--dry-run`; unknown option → error, exit 1
- `main()` order:
  1. `parse_args` → banner → `detect_distro`
  2. Decide `run_system`: `--system` → yes, `--user` → no, default → only if no marker file
  3. `--dry-run` → print what would run, exit (before any system change, incl. `bootstrap_deps`)
  4. `start_log_capture`
  5. If `run_system`: `bootstrap_deps` → `ensure_sudo` → `system_layer`
  6. `user_layer || true` → final log line

## Key Conventions

- Privileged commands go through `as_root`, never bare `sudo`.
- Every modification of user shell/editor configs goes through `backup_config()` first.
- GitHub version detection uses the API + `jq` (`.tag_name`); validate responses with
  `validate_github_api_response`, check download URLs with `check_url_exists`.
- Failure of a single step must never abort the whole script: the step returns 1,
  the runner logs and continues.
- Shared files under `/opt` and `/usr/local/share/profile` are root-owned and world-readable;
  anything a user must write to (nvim config, `.tmux.conf.local`, `.zshrc`) lives in `$HOME`.
- Tools install to standard locations (`/usr/local/bin`, `/opt`, package managers).
- Bash arrays/associative arrays require Bash ≥ 4; the script targets Linux only, not macOS/BSD.

## Vim Configuration ([vimrc](vimrc))

- UTF-8 encoding, 4-space tabs with auto-indent, Python-oriented settings
- No backup/swap files
- Buffer navigation with Ctrl+N / Ctrl+P
- Mouse disabled by default
- Colorscheme line is commented out

## Hostname Management ([rename_host.sh](rename_host.sh))

Renames the hostname with validation (`^[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?$`), requires root:

```bash
sudo ./rename_host.sh <new-hostname>                  # replaces TEMPLATE placeholder
sudo ./rename_host.sh <old-hostname> <new-hostname>   # replaces old hostname
```

Updates (files missing from the list are skipped silently): `hostnamectl set-hostname`,
`/etc/hosts`, `/etc/hostname`, `/etc/mailname`, `/etc/postfix/main.cf`.

## Postfix Configuration ([postfix.txt](postfix.txt))

Reference for Gmail SMTP relay setup. Not automated — manual configuration required.

## Working with This Repository

When modifying scripts:
- Mind the distro abstraction: new packages must go through `pkg_name()` mapping,
  not hardcoded package manager calls
- New system-wide tools: add a `sys_*` function, register it in `system_layer()`, and update
  the `--dry-run` text in `main()` and the README table
- Test architecture detection and package resolution on both x86_64 and aarch64,
  and on both a Debian-family and an RPM-family system (`--dry-run` is a cheap smoke test)
- Keep the error-handling pattern: check operation success, clean up on failure,
  log a descriptive error via `log_error`
- Shell config changes should use `backup_config()` and be idempotent where possible
  (grep before appending, e.g. `user_zshrc()`, `user_tmux()`)
- Do not edit `profile.sh.old`
