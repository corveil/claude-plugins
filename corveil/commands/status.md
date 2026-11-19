---
description: Show whether Claude Code is connected to Corveil, and to which organization.
allowed-tools: Bash(corveil connect claude-code:*), Bash(command -v corveil), Bash(echo:*), Bash(true)
---

```json
!`if ! command -v corveil >/dev/null 2>&1; then echo '{"status": "cli_missing"}'; elif ! corveil connect claude-code --help >/dev/null 2>&1; then echo '{"status": "cli_outdated"}'; else corveil connect claude-code status --wait 20s 2>/dev/null; fi; true`
```

Summarize this in one or two sentences: connected or not, the Corveil organization and URL, and what to do next if anything. If it is `pending`, run `corveil connect claude-code status --wait 2m` with the Bash tool. If it is `cli_missing` or `cli_outdated`, give the install command from `/corveil:connect` (it also upgrades). Never print an API key.
