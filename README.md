## Profile

Автоматическая установка и настройка Linux-окружения: zsh, tmux, nvim, lazygit и другие инструменты.

Поддерживаемые дистрибутивы: Debian/Ubuntu, Rocky Linux, AlmaLinux, Fedora.
Архитектуры: x86_64, aarch64.

Скрипт работает в два слоя:

- **Системный слой** — ставится один раз на машину: пакеты, бинарники, Node.js, uv, общие oh-my-zsh и tmux.
  Требует root или `sudo`.
- **Пользовательский слой** — запускается для каждого пользователя: `~/.zshrc`, `~/.vimrc`, tmux, конфиг nvim,
  login shell. Пакеты не ставит.

## Установка

### Обычный запуск

Системный слой ставится, только если его ещё нет (маркер `/usr/local/share/profile/.system-installed`),
затем выполняется пользовательский слой для текущего пользователя.

```shell
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh)
```

Чтобы настроить root, запусти ту же команду ещё раз под root (`sudo -i`) — системный слой будет пропущен,
выполнится только пользовательский.

### Только пользовательский слой

```shell
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --user
```

### Переустановка / обновление системного слоя

```shell
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --system
```

### Просмотр без установки

```shell
bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --dry-run
```

Версия Node.js задаётся переменной `NODE_MAJOR` (по умолчанию `26`):

```shell
NODE_MAJOR=24 bash <(curl -fsSL https://raw.githubusercontent.com/mas-kon/profile/main/profile.sh) --system
```

## Что ставится

### Системный слой

| Компонент | Куда |
|-----------|------|
| Базовые пакеты (zsh, tmux, vim, git, jq, ripgrep, mc, htop, gping…) | пакетный менеджер |
| lazygit, lazyssh | `/usr/local/bin` |
| bottom (btm) | пакет `.deb` / `.rpm` |
| Neovim | `/opt/nvim-<версия>`, симлинк в `/usr/local/bin/nvim` |
| Node.js (NodeSource) + `tree-sitter-cli` | пакет `nodejs`, глобальный npm |
| uv | `/usr/local/bin` |
| Oh-My-Zsh + плагины | `/opt/oh-my-zsh` |
| tmux (gpakosz/.tmux) | `/opt/tmux` |
| Общие настройки zsh (алиасы, PATH, completions) и vimrc | `/usr/local/share/profile/` |

### Пользовательский слой

| Что | Результат |
|-----|-----------|
| `~/.zshrc` | одна строка `source /usr/local/share/profile/common.zsh`; старый файл сохраняется в `.bak.<время>` |
| `~/.vimrc` | симлинк на общий vimrc |
| tmux | симлинк `~/.tmux.conf`, свой `~/.tmux.conf.local` (prefix Ctrl+a, resurrect, continuum, sessionist) |
| Neovim config | `~/.config/nvim` из `mas-kon/nvim` |
| Login shell | zsh |

## Общие настройки zsh

Алиасы, PATH, тема и плагины лежат в `/usr/local/share/profile/common.zsh` и подключаются из `~/.zshrc`.
Файл генерируется скриптом: правь его логику в `profile.sh` и запусти `--system` — изменения увидят все пользователи.
Тему и список плагинов можно переопределить в `~/.zshrc` **выше** строки с `source`.

## Лог и бэкапы

Каждый запуск пишет лог в `~/profile_install_<время>.log`. Перед изменением конфигов
делается бэкап `<файл>.bak.<время>`.

Если остались `~/.oh-my-zsh`, `~/.tmux`, `~/.nvm` от старой версии скрипта, они больше не используются —
после проверки нового окружения их можно удалить.

## Старая версия

Предыдущая версия скрипта (установка в `$HOME`, интерактивное меню, режимы `--min` / `--full`)
сохранена как [profile.sh.old](profile.sh.old).
