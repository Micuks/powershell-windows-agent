# powershell-windows-agent

Claude Code / Codex / Cursor Agent skill for **Windows PowerShell** shell workflows.

Teaches agents to avoid bash-only syntax (`&&`, heredoc, `curl` alias), handle long-running processes in Cursor's Shell tool, and dodge UTF-8 encoding traps on PowerShell 5.1.

## Install (via dotfiles)

This repo is a [chezmoi dotfiles](https://github.com/Micuks/dotfiles) submodule. On a new Windows machine:

```powershell
chezmoi init Micuks/dotfiles --apply
chezmoi cd
git submodule update --init agent-skills/powershell-windows-agent
~/.local/bin/agent-skills-update   # Git Bash or pwsh
```

The skill is linked into `~/.claude/skills`, `~/.codex/skills`, and `~/.cursor/skills` **only on Windows**.

## Manual install

```powershell
git clone https://github.com/Micuks/powershell-windows-agent.git
# symlink repo root into each agent skills directory as powershell-windows-agent
```

## License

MIT. See [ATTRIBUTION.md](ATTRIBUTION.md).
