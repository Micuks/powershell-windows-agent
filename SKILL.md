---
name: powershell-windows-agent
description: >-
  Run shell commands correctly on Windows PowerShell for Claude Code, Codex, and
  Cursor Agent. Use when OS is Windows, shell is PowerShell, translating bash
  snippets, chaining commands, git commit, long-running dev servers, or fixing
  && / heredoc / curl / encoding errors. Do not use on macOS or Linux.
license: MIT
---

# PowerShell / Windows Agent Shell

Default shell on Windows is **PowerShell** (often 5.1; prefer **pwsh** 7+ when available).
Do not paste bash-only syntax unless running explicitly inside Git Bash.

## Shell choice

| Tool | Windows default | Notes |
|------|-----------------|-------|
| Claude Code | PowerShell tool (`pwsh`) | Git Bash optional if installed |
| Codex | PowerShell / `pwsh` | Same |
| Cursor Agent | PowerShell in Shell tool | `block_until_ms` affects output capture |

**Rules**

1. Prefer `pwsh` (PowerShell 7+), not `powershell.exe` (5.1), when you control the executable.
2. Git Bash is optional — never assume `bash`, `grep`, or `&&` work.
3. Use **absolute paths**; working directory may not persist between tool calls.
4. Use `curl.exe`, not `curl` (PowerShell aliases `curl` to `Invoke-WebRequest`).

## Command chaining

**Use `;` to chain — not `&&` / `||`.** PowerShell 5.x does not support `&&`.

```powershell
# Wrong
git add . && git commit -m "msg" && git push

# Correct
git add . ; git commit -m "msg" ; git push
```

When a later step must run only if the previous succeeded:

```powershell
git add .
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
git commit -m "msg"
if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
git push
```

## Forbidden bash habits on Windows

| Bash / sh | PowerShell | Notes |
|-----------|------------|-------|
| `&&` / `\|\|` | `;` or `if ($LASTEXITCODE -eq 0) { ... }` | PS 7+ has `&&` but avoid for portability |
| `export VAR=val` | `$env:VAR = "val"` | Session only |
| `$VAR` (env) | `$env:VAR` | |
| `$(cat <<'EOF' ... EOF)` | Here-string or single-line `-m` | Heredoc breaks many agent allowlists |
| `curl` | `curl.exe` | Avoid `Invoke-WebRequest` alias trap |
| `/dev/null` | `$null` or `\| Out-Null` | |
| `2>/dev/null` | `2>$null` | |
| `mkdir -p dir` | `New-Item -ItemType Directory -Force -Path dir` | |
| `rm -rf dir` | `Remove-Item -Recurse -Force dir` | |
| `touch file` | `New-Item -ItemType File -Path file -Force` | |
| `which cmd` | `Get-Command cmd` | |
| `sleep 5` | `Start-Sleep -Seconds 5` | |
| `grep pat file` | `Select-String -Path file -Pattern pat` or `rg` | |
| `cat file` | `Get-Content file` | |
| `tail -n 25 log` | `Get-Content log -Tail 25` | After command finishes |
| `sed` / `awk` | `-replace`, `Select-Object`, `ForEach-Object` | |
| `chmod +x` | Not needed for `.ps1`; use `Set-ExecutionPolicy` if blocked | |
| `./script.sh` | `.\script.ps1` or Git Bash for `.sh` only | |

Permanent env var:

```powershell
[Environment]::SetEnvironmentVariable("VAR", "value", "User")
```

## Git commit (agent-safe)

Prefer **single-line** messages — avoids allowlist / approval issues.

```powershell
# Correct
git commit -m "fix: handle null pointer in parser"

# Wrong — bash heredoc
git commit -m "$(cat <<'EOF'
...
EOF
)"

# Wrong — PowerShell here-string in -m (often blocked)
git commit -m @"
multi
line
"@
```

Multi-line body when truly needed (after explicit approval):

```powershell
git commit -m @"
feat: short summary

Optional body line.
"@
```

**Never** chain git steps with `&&`; use `;` or separate invocations.

## Long-running processes (Cursor / agents)

Do **not** block on servers, `mvn spring-boot:run`, `npm run dev`, watch modes.

**Cursor Shell tool:** set `block_until_ms: 0` to background; poll logs or hit a health URL.

```powershell
# Wrong in agent shell — no output until exit, may hang forever
npm run dev 2>&1 | Select-Object -Last 25

# Correct — plain command with adequate block_until_ms, or background
npm run dev
```

**PowerShell background one-liner:**

```powershell
Start-Process -NoNewWindow -WorkingDirectory "C:\path\to\project" `
  -FilePath "npm" -ArgumentList "run","dev"
```

Verify startup with `curl.exe http://localhost:PORT/health`, not by waiting for the process to exit.

## Piping traps (Cursor agent shell)

Do **not** pipe long-running commands through `Select-Object -Last` / `-First`.
PowerShell buffers the entire upstream stream before `-Last` emits — agent shell shows **zero output** until the process exits.

```powershell
# Wrong
mvn test 2>&1 | Select-Object -Last 30

# Correct
mvn test
# then: Get-Content .build.log -Tail 30
```

## Calling `.ps1` from bash / hooks

`pwsh -File script.ps1` does **not** honor POSIX `--`.

```bash
# Wrong — parse error / ambiguous parameter
pwsh -NoProfile -File scripts/foo.ps1 -- file1 file2

# Correct — named parameter
pwsh -NoProfile -File scripts/foo.ps1 -Paths file1 file2
```

Tests must use `pwsh -File`, not in-process `& $script -- $args` (masks CLI bugs).

## File encoding (critical)

**Do not** use PowerShell 5.1 `Get-Content` + `-replace` + `Set-Content -Encoding UTF8` on UTF-8 source files with non-ASCII text (e.g. Chinese). Default read encoding is system ANSI → **mojibake**.

1. Prefer editor / agent file tools for source edits.
2. If PowerShell must read UTF-8:

```powershell
[System.IO.File]::ReadAllText('file.ts', [System.Text.Encoding]::UTF8)
```

3. Before printing non-ASCII in PS 5.1:

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
$OutputEncoding = [System.Text.Encoding]::UTF8
```

Upgrade to **PowerShell 7+** when possible (UTF-8 by default).

## Paths and quoting

- Quote paths with spaces: `"C:\Program Files\app\bin.exe"`.
- Forward slashes often work in .NET tooling; backslashes are fine in PS strings.
- In JSON (hooks, config), escape backslashes: `"C:\\Users\\..."`.

## Quick diagnostics

```powershell
$PSVersionTable.PSVersion    # 7.x preferred
$env:OS                       # Windows_NT
Get-Command pwsh, git, node  # what is on PATH
```

## When to load this skill

- User info shows **OS: win32** or **Shell: powershell**
- Commands fail with `&&` not recognized, heredoc parse errors, or `curl` behaving like `Invoke-WebRequest`
- Agent shell hangs on dev servers or shows empty output mid-build
- Git commit triggers extra permission prompts on Windows

## Sources

Synthesized from community patterns (nebula-studio, claude-skill-registry, CasualCastle, scorekit, unity-helpers bash-pwsh-invocation). See `README.md` in this repo.
