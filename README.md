# homebrew-wolfmux

Homebrew tap for [Wolfmux](https://github.com/ammarfarooqi/wolfmux), a tool that runs a team of AI coding agents in tmux panes and git worktrees. macOS only.

## Install

```
brew install ammarfarooqi/wolfmux/wolfmux
```

Homebrew only installs the commands (`teamctl`, `claude-fable`, `claude-glm`, `codex-astra`). Then run this once. It sets up your home folder (launchers in `~/bin`, `~/.config/wolfmux`, Claude permission rules in `~/.claude/settings.json`, a PATH block in `~/.zshrc`) and backs up what it changes:

```
bash "$(brew --prefix wolfmux)/libexec/install.sh"
```

Then check your machine with `teamctl doctor`.

## Update

```
brew update && brew upgrade wolfmux
```

After an upgrade, run the `install.sh` line again to refresh the files in your home folder.
