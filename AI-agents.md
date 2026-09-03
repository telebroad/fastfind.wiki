# Making fastfind the default search for AI agents

Two layers, and both are worth having. The first makes the agent reach for `fastfind`
by default; the second stops the one command that can take a machine down.

## 1. Tell the agent to prefer it

Each tool reads its own file, so the same block goes in each one you use:

| Tool | File |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| Gemini | `~/.gemini/GEMINI.md` |
| Cursor | `~/.cursor/rules` |

They do not follow includes, so the content is duplicated rather than shared.

````markdown
## Searching files — use `fastfind`, never search from the root

`fastfind` is installed and on PATH. Use it instead of `find` and instead of a
recursive `grep`. It is roughly ten times faster, it does not follow reparse
points, and it skips `node_modules` and friends by default.

```bash
fastfind cache.go                     # by name, under the current directory
fastfind -home '*.pem'                # the whole user profile
fastfind -in <dir> <name>             # somewhere specific
fastfind -g 'func main' -name '*.go'  # by CONTENT; -i -w -v -F -l -c -n -A -B -C
                                # all mean what they mean in grep(1)
```

**Never run `find /` or `grep -r /`.** On Windows `/` is the whole system drive
plus its virtual mounts, so the walk never finishes — and when the shell that
started it goes away the child is orphaned and spins a core until reboot.

A plain `grep` in a pipeline (`docker ps | grep nsq`) is filtering a stream, not
searching the filesystem. That stays exactly as it is.
````

Add the config-reading section too, which is the half people forget:

````markdown
## Reading config files — do not print secrets

Do not `cat` or `grep` a config file to find out what is in it. The values land
in the terminal, in the scrollback, and in this session's stored transcript,
where they will outlive the reason they were shown.

```bash
fastfind -json config.json              # every key path; values described, never printed
fastfind -get database.host cfg.json    # ONE value, deliberately, by dotted path
fastfind -g PASSWORD -mask -name '.env' # find the key, not the secret
```

Never paste a credential into a reply, a commit message, or a file.
````

## 2. Enforce the dangerous case with a hook

This part is Claude Code specific — it is the tool with a hook system. Guidance
is not enough on its own: a model that forgets once can leave a process spinning
for days. A `PreToolUse` hook refuses a search rooted at the top of a
filesystem, and only that.

**What it must not do** matters more than what it does. These are all legitimate
and must pass through untouched:

```bash
docker ps | grep nsq       # a stream filter, not a file search
grep -n TODO main.go       # one named file
find . -name '*.go'        # bounded, and finishes
git grep pattern           # a different tool entirely
```

Only `find /`, `grep -r /` and the drive-root spellings are refused.

Save this as `~/.claude/hooks/guard-search.ps1`:

```powershell
$ErrorActionPreference = 'Stop'

function Approve {
    '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"allow"}}'
    exit 0
}
function Deny([string]$reason) {
    @{ hookSpecificOutput = @{
        hookEventName            = 'PreToolUse'
        permissionDecision       = 'deny'
        permissionDecisionReason = $reason
    }} | ConvertTo-Json -Depth 5 -Compress
    exit 0
}

try {
    $raw = [Console]::In.ReadToEnd()
    if (-not $raw) { Approve }
    $command = ($raw | ConvertFrom-Json).tool_input.command
    if (-not $command) { Approve }

    $rootPattern = '(/|//|/[a-zA-Z]|/[a-zA-Z]/|[a-zA-Z]:|[a-zA-Z]:[\/])'

    foreach ($stage in ($command -split '\||&&|\|\||;')) {
        $stage = $stage.Trim()
        if (-not $stage) { continue }
        $words = $stage -split '\s+' | Where-Object { $_ -and $_ -notmatch '^\w+=' -and $_ -ne 'sudo' }
        if ($words.Count -lt 2) { continue }
        $program = Split-Path -Leaf $words[0]

        if ($program -match '^find(\.exe)?$') {
            foreach ($word in $words[1..($words.Count - 1)]) {
                if ($word.StartsWith('-')) { break }
                if ($word.Trim('"', "'") -match "^$rootPattern$") {
                    Deny "A find rooted at $word does not terminate. Use: fastfind <name>, fastfind -home <name>, or fastfind -in <dir> <name>."
                }
            }
        }

        if ($program -match '^(grep|rg|egrep|fgrep)(\.exe)?$') {
            if ($stage -notmatch '(^|\s)-{1,2}[a-zA-Z]*[rR]') { continue }
            foreach ($word in $words[1..($words.Count - 1)]) {
                if ($word.StartsWith('-')) { continue }
                if ($word.Trim('"', "'") -match "^$rootPattern$") {
                    Deny "A recursive grep rooted at $word walks the entire drive. Use: fastfind -g <regex>, with -i -w -v -F -l -c -n -A -B -C as in grep(1)."
                }
            }
        }
    }
} catch {
    Approve    # never let a fault here block real work
}

Approve
```

Then in `~/.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "pwsh -NoProfile -File \"C:\Users\YOU\.claude\hooks\guard-search.ps1\"",
            "timeout": 10,
            "statusMessage": "checking the search is bounded"
          }
        ]
      }
    ]
  }
}
```

Use an absolute path — `%USERPROFILE%` is not reliably expanded depending on how
the hook is invoked. The `Bash|PowerShell` matcher covers both shells, since
`CLAUDE_CODE_USE_POWERSHELL_TOOL=1` changes which tool is used.

Restart Claude Code, or open `/hooks` once, for the settings to be re-read.

## 3. Let it run without a prompt

Claude Code asks before running an unrecognised command. `fastfind` only ever reads, so
it is safe to allow outright — in `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Bash(fastfind:*)", "PowerShell(fastfind:*)"]
  }
}
```

Both spellings, because `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` changes which tool
carries the command.

## Testing the hook

Pipe a payload straight at it — a hook is just a program reading JSON on stdin.

```bash
echo '{"tool_input":{"command":"find / -name x"}}'   | pwsh -NoProfile -File guard-search.ps1
echo '{"tool_input":{"command":"docker ps | grep x"}}' | pwsh -NoProfile -File guard-search.ps1
```

The first should deny, the second allow. Check both — a guard that blocks piped
`grep` is far more disruptive than the problem it was written to prevent.

## Why bother

On one machine, thirty orphaned `find.exe` processes were found running
together, each from an earlier session, each spinning a full core. They had
burned **236 core-hours** between them and had to be killed by hand.

`find /` never terminates on Windows, and the orphan outlives the shell that
started it. That is the failure this exists to prevent.
