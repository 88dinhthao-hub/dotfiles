# Dotfiles & Machine Bootstrap (`mise`)

This repository stores personal dotfiles under [`files/`](files/) and a [`mise.toml`](mise.toml) bootstrap configuration to provision a new **Linux** machine with `mise`.

## What `mise.toml` configures

- **Linux-only Homebrew packages (`[bootstrap.packages]`, `os = "linux"`)**
  - `brew:herdr`
  - `brew:xonsh`
  - `brew:starship`
  - `brew:neovim` (`nvim`)
- **Dotfiles (`[dotfiles]`)**
  - `~/.bashrc` ← `files/bashrc` (`symlink`)
  - `~/.zshrc` ← `files/zshrc` (`symlink`)
  - `~/.gitconfig` ← `files/gitconfig` (`copy`)
  - `~/.config/starship.toml` ← `files/starship.toml` (`symlink`)
  - `~/.config/kitty` ← `files/kitty` (`symlink`)

> `mise`, Homebrew (`brew`), and `kitty` are installed manually before running `mise bootstrap` (no bootstrap hooks are used).

---

## Prerequisites on a New Linux Machine

- Linux (`x86_64` or `arm64`) with `sudo` access.
- Base utilities (`curl`, `git`, `openssh-client` for SSH Git URLs). On Debian/Ubuntu, Homebrew also recommends:
  ```bash
  sudo apt-get update && sudo apt-get install -y build-essential procps curl file git
  ```
- SSH key configured for GitHub if cloning via `git@github.com:88dinhthao-hub/dotfiles.git` (or use the HTTPS URL).
- *(Optional, referenced by configs)*: `JetBrainsMono Nerd Font` (used by `files/kitty/kitty.conf`) and `zoxide` (initialized in `files/bashrc`).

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

### 3. Install `kitty` manually (official installer)

Run the official installer from [kitty's website](https://sw.kovidgoyal.net/kitty/binary/):

```bash
curl -L https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin
```

Link `kitty` and `kitten` into `~/.local/bin` (and optionally add desktop entries on Linux):

```bash
mkdir -p ~/.local/bin ~/.local/share/applications
ln -sf ~/.local/kitty.app/bin/kitty ~/.local/kitty.app/bin/kitten ~/.local/bin/
cp ~/.local/kitty.app/share/applications/kitty.desktop ~/.local/share/applications/
cp ~/.local/kitty.app/share/applications/kitty-open.desktop ~/.local/share/applications/
sed -i "s|Icon=kitty|Icon=$(readlink -f ~)/.local/kitty.app/share/icons/hicolor/256x256/apps/kitty.png|g" ~/.local/share/applications/kitty*.desktop
sed -i "s|Exec=kitty|Exec=$(readlink -f ~)/.local/kitty.app/bin/kitty|g" ~/.local/share/applications/kitty*.desktop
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

Install `herdr`, `xonsh`, `starship`, `neovim` via `brew` (Linux only) and deploy `[dotfiles]`:

```bash
mise bootstrap --force-dotfiles
```

> **Why `--force-dotfiles`?** Fresh Linux accounts already contain a default `~/.bashrc` (and sometimes `~/.gitconfig`), and `mise` refuses to overwrite existing files with symlinks unless `--force-dotfiles` is passed. Omit `--force-dotfiles` to inspect or back up existing files manually first, or run parts separately with `mise bootstrap --only packages` and `mise dot apply`.

### 7. Ensure Linuxbrew is on `PATH`

`mise` does not add `/home/linuxbrew/.linuxbrew/bin` to your shell `PATH` automatically. Ensure your shell startup file includes:

```bash
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

For `bash`, add that line to `~/.bashrc` (or `~/.profile`). For `xonsh`, add `/home/linuxbrew/.linuxbrew/bin` to `$PATH` in `~/.xonshrc`. Then open a new shell.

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
curl -L https://sw.kovidgoyal.net/kitty/installer.sh | sh /dev/stdin
```

---

## Notes on Included Config Files

- `files/bashrc` currently references `/home/thao/.local/bin`, includes an escaped `eval "\$(/home/thao/.local/bin/mise activate bash)"` line from the initial commit, and does not yet include `brew shellenv`. Update `files/bashrc` if deploying to a username other than `thao` or to clean up/extend `PATH` across machines.
- `~/.gitconfig` uses `mode = "copy"` so machine-local Git settings (such as `[core] sshCommand`) do not dirty the repository. To copy edits from `~/.gitconfig` back into `files/gitconfig`, run `mise dot add ~/.gitconfig` inside `~/dotfiles`.
