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

### 7. Reload your shell (and `PATH` for non-Bash shells)

For **`bash`** (including new `kitty` windows/tabs), `files/bashrc` automatically adds `~/.local/bin` and Linuxbrew (`brew shellenv`) to `PATH` and activates `starship`, `mise`, and `zoxide` in the proper `PROMPT_COMMAND` order once `mise bootstrap --force-dotfiles` links `~/.bashrc`:

```bash
exec bash
```

> **Important:** Do **not** append `mise activate bash` manually with double quotes (e.g. `echo "eval \"\$(mise activate bash)\"" >> ~/.bashrc`), as an escaped `\$` inside `eval "..."` word-splits the activation script and causes `bash: export: ...: not a valid identifier` and `PROMPT_COMMAND` syntax errors. `files/bashrc` already includes `eval "$(mise activate bash)"`.

If you use **`zsh`** or **`xonsh`** instead of `bash`, ensure `~/.local/bin` and Linuxbrew are added to that shell's startup file (`~/.zshrc` or `~/.xonshrc`):

```bash
export PATH="$HOME/.local/bin:$PATH"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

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

Upgrade `kitty` later by re-running the official installer safely via a temporary file:

```bash
TMP_INSTALLER="$(mktemp)" && \
  curl -fsSL --retry 3 https://sw.kovidgoyal.net/kitty/installer.sh -o "$TMP_INSTALLER" && \
  sh "$TMP_INSTALLER" launch=n && \
  rm -f "$TMP_INSTALLER"
```

---

## Troubleshooting on a New Machine

- **`Command 'herdr' not found` (or `starship` / `nvim` / `xonsh` missing) when opening `kitty`:**
  - Make sure `mise bootstrap --force-dotfiles` finished the `[dotfiles]` phase so `~/.bashrc` symlinks to `files/bashrc` (check with `mise dot status -v`). Without `--force-dotfiles`, Ubuntu's default `~/.bashrc` stays in place and does not load `/home/linuxbrew/.linuxbrew/bin/brew shellenv`.
- **`bash: export: ...: not a valid identifier` or `PROMPT_COMMAND` syntax error on shell startup:**
  - Caused by an improperly escaped `eval "\$(mise activate bash)"` line or wrong hook order (`starship init bash` must run before `mise activate bash` and `zoxide init bash`). Re-link `files/bashrc` with `mise dot apply --force` and open a new terminal tab.
- **`curl: (6) Could not resolve host: sw.kovidgoyal.net` during `kitty` install:**
  - `[bootstrap.hooks.post-packages]` in `mise.toml` automatically retries DNS/network failures and falls back to GitHub (`raw.githubusercontent.com` + `github.com/kovidgoyal/kitty/releases/latest`). If a bootstrap run ever stops mid-way, re-run `mise bootstrap --force-dotfiles`.

---

## Notes on Included Config Files

- `files/bashrc` adds `~/.local/bin` and Linuxbrew (`/home/linuxbrew/.linuxbrew/bin/brew shellenv`) to `PATH`, and activates `starship`, `mise`, and `zoxide` (in that order so all `PROMPT_COMMAND` hooks are preserved).
- `~/.gitconfig` uses `mode = "copy"` so machine-local Git settings (such as `[core] sshCommand`) do not dirty the repository. To copy edits from `~/.gitconfig` back into `files/gitconfig`, run `mise dot add ~/.gitconfig` inside `~/dotfiles`.
