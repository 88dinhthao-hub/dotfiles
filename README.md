# Dotfiles & Machine Bootstrap (`mise`)

This repository stores personal dotfiles under [`files/`](files/) and a [`mise.toml`](mise.toml) bootstrap configuration to provision a new **Linux** machine with `mise`.

## What `mise.toml` configures

- **Linux-only Homebrew packages (`[bootstrap.packages]`, `os = "linux"`)**
  - `brew:herdr`
  - `brew:xonsh`
  - `brew:starship`
  - `brew:neovim` (`nvim`)
- **Linux-only `kitty` hook (`[bootstrap.hooks.post-packages]`)**
  - Runs only on Linux when `kitty` is not already installed, downloading the official installer to a temp file with retries and a GitHub fallback if `sw.kovidgoyal.net` is unreachable.
  - Links `kitty` and `kitten` into `~/.local/bin/` and installs `kitty.desktop` / `kitty-open.desktop` into `~/.local/share/applications/`.
- **Dotfiles (`[dotfiles]`)**
  - `~/.bashrc` ← `files/bashrc` (`symlink`)
  - `~/.zshrc` ← `files/zshrc` (`symlink`)
  - `~/.gitconfig` ← `files/gitconfig` (`copy`)
  - `~/.config/starship.toml` ← `files/starship.toml` (`symlink`)
  - `~/.config/kitty` ← `files/kitty` (`symlink`)

> `mise` and Homebrew (`brew`) are installed manually before running `mise bootstrap`.

---

## Prerequisites on a New Linux Machine

- Linux (`x86_64` or `arm64`) with `sudo` access.
- Base utilities (`curl`, `git`, `openssh-client` for SSH Git URLs). On Debian/Ubuntu, Homebrew also recommends:
  ```bash
  sudo apt-get update && sudo apt-get install -y build-essential procps curl file git
  ```
- SSH key configured for GitHub if cloning via `git@github.com:88dinhthao-hub/dotfiles.git` (or use the HTTPS URL).
- *(Optional, referenced by `files/bashrc`)*: `zoxide`.

---

## Step-by-Step: Apply Config to a New Machine

### 1. Install `mise` manually

```bash
curl https://mise.run | sh
export PATH="$HOME/.local/bin:$PATH"
mise --version
```

### 2. Install Homebrew (`brew`) manually

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
brew --version
```

### 3. Install JetBrainsMono Nerd Font

```bash
brew install --cask font-jetbrains-mono-nerd-font
```

### 4. Clone the repository and trust `mise.toml`

```bash
git clone git@github.com:88dinhthao-hub/dotfiles.git ~/dotfiles
cd ~/dotfiles
mise trust
```

*(Alternative one-step clone + apply via `mise bootstrap --from`:)*

```bash
mise bootstrap --from git@github.com:88dinhthao-hub/dotfiles.git --from-dir ~/dotfiles --force-dotfiles
```

### 5. Preview the bootstrap plan (recommended)

```bash
mise bootstrap plan
mise bootstrap --dry-run
mise dot diff
```

### 6. Run `mise bootstrap`

Install `herdr`, `xonsh`, `starship`, `neovim` via `brew` (Linux only), install `kitty` via the `post-packages` hook, and deploy `[dotfiles]`:

```bash
mise bootstrap --force-dotfiles
```

> **Why `--force-dotfiles`?** Fresh Linux accounts already contain a default `~/.bashrc` (and sometimes `~/.gitconfig`), and `mise` refuses to overwrite existing files with symlinks unless `--force-dotfiles` is passed. Omit `--force-dotfiles` to inspect or back up existing files manually first, or run parts separately with `mise bootstrap --only packages` and `mise dot apply`.

### 7. Ensure `~/.local/bin` and Linuxbrew are on `PATH`

`mise` does not add `/home/linuxbrew/.linuxbrew/bin` to your shell `PATH` automatically. Ensure your shell startup file includes:

```bash
export PATH="$HOME/.local/bin:$PATH"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

For `bash`, add those lines to `~/.bashrc` (or `~/.profile`). For `xonsh`, add `~/.local/bin` and `/home/linuxbrew/.linuxbrew/bin` to `$PATH` in `~/.xonshrc`. Then open a new shell.

### 8. Verify everything

```bash
cd ~/dotfiles
mise bootstrap status
mise bootstrap packages status
mise dot status -v
which mise brew kitty herdr xonsh starship nvim
```

---

## Updating & Re-Applying Later

Pull changes and re-run bootstrap:

```bash
cd ~/dotfiles
git pull
mise bootstrap
```

Or with `--from`:

```bash
mise bootstrap --from git@github.com:88dinhthao-hub/dotfiles.git --from-dir ~/dotfiles --update
```

Upgrade the `brew` packages managed by `mise.toml`:

```bash
cd ~/dotfiles
mise bootstrap packages upgrade
```

Upgrade `kitty` later by re-running the official installer:

```bash
curl -fsSL https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin launch=n
```

---

## Notes on Included Config Files

- `files/bashrc` currently references `/home/thao/.local/bin`, includes an escaped `eval "\$(/home/thao/.local/bin/mise activate bash)"` line from the initial commit, and does not yet include `brew shellenv`. Update `files/bashrc` if deploying to a username other than `thao` or to clean up/extend `PATH` across machines.
- `~/.gitconfig` uses `mode = "copy"` so machine-local Git settings (such as `[core] sshCommand`) do not dirty the repository. To copy edits from `~/.gitconfig` back into `files/gitconfig`, run `mise dot add ~/.gitconfig` inside `~/dotfiles`.
