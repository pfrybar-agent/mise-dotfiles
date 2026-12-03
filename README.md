# Mise Dotfiles

Configuration for macOS and Linux environments using Mise for package
installation and dotfile configuration.

## Installation

### Mise only

```sh
mise -E personal bootstrap \
  --from https://github.com/pfrybar/mise-dotfiles.git \
  --from-dir ~/.dotfiles \
  --config-dir . \
  --save-env
```

`-E personal` adds the tools in `config.personal.toml`, and `--save-env` makes
later `mise` commands on this machine include them too.

Machine-specific settings go in `~/.gitconfig.local` (Git, including credential
helpers) and `~/.zshrc.local` (zsh). The bootstrap leaves both files alone.

Tools for one machine go in `~/.config/mise/config.local.toml`, which Git
ignores. `mise use -g` writes to the committed `config.toml`, so use the
`mise-local` shell function instead:

```sh
mise-local kubectl@latest
```

It runs `mise use --path ~/.config/mise/config.local.toml`. To remove a tool,
run `mise unuse --path ~/.config/mise/config.local.toml kubectl`.

### Full macOS setup

This sequence assumes a fresh machine, with the SSH signing key at
`~/.ssh/git_signing_key`.

```sh
xcode-select --install

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

if [ -x /opt/homebrew/bin/brew ]; then
  eval "$(/opt/homebrew/bin/brew shellenv)"
fi

curl -fsSL https://raw.githubusercontent.com/pfrybar/mise-dotfiles/main/Brewfile | brew bundle install --file=-

# if installing on a work laptop, exclude '-E personal' and '--save-env'
mise -E personal bootstrap \
  --from https://github.com/pfrybar/mise-dotfiles.git \
  --from-dir ~/.dotfiles \
  --config-dir . \
  --save-env

ZSH_PATH="$(command -v zsh)"
grep -qxF "$ZSH_PATH" /etc/shells || printf '%s\n' "$ZSH_PATH" | sudo tee -a /etc/shells
chsh -s "$ZSH_PATH"
```

## Updating

### Brew packages

```sh
brew update && brew upgrade && brew cleanup
```

### Mise packages
```sh
mise upgrade
```

### zprezto
```sh
mise bootstrap repos update ~/.zprezto
```

## Tests

GitHub Actions checks the installer on Linux and macOS, including the Apple
Silicon Homebrew environment. It also tests configuration syntax, Git, Emacs,
Emacs package installation, tmux, Prezto startup, and Atuin initialization.
See the workflow for details.

Renovate opens pull requests to update the Mise version CI installs and the
actions. New Node major versions wait for approval on its Dependency Dashboard
issue.
