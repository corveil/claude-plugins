---
description: Stop routing Claude Code through Corveil.
allowed-tools: Bash(corveil connect claude-code:*), Bash(command -v corveil), Bash(echo:*), Bash(true)
---

```json
!`if ! command -v corveil >/dev/null 2>&1; then echo '{"status": "cli_missing"}'; elif ! corveil connect claude-code --help >/dev/null 2>&1; then echo '{"status": "cli_outdated"}'; else corveil connect claude-code disconnect 2>/dev/null; fi; true`
```

If `status` is `cli_missing` or `cli_outdated`, the Corveil CLI is not installed, or is too old to know about Claude Code; say so in one sentence.

If `status` is `failed`, quote `error` exactly. When it contains `operation not permitted` or `read-only file system`, Claude Code's sandbox is on and doesn't let commands change Claude Code's settings (`~/.claude/settings.json`), so nothing was changed. Give them `corveil connect claude-code disconnect` to run in a regular terminal (outside Claude Code), and tell them to start a new Claude Code session afterwards. Don't run it again yourself, with or without the sandbox, and don't ask to turn the sandbox off. For any other `error`, suggest running `/corveil:disconnect` again.

Otherwise, tell the person, in one or two sentences, what changed and that their Corveil key is still active (they can revoke it under People & Access > API Keys). If `removed` lists only `CORVEIL_URL`, Claude Code wasn't routed through Corveil, so any proxy settings of their own were left as they were.

Never print, echo or ask for an API key, token or password.
