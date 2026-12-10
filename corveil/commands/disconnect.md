---
description: Stop routing Claude Code through Corveil.
allowed-tools: Bash(corveil connect claude-code:*), Bash(command -v corveil), Bash(echo:*), Bash(true)
---

```json
!`if ! command -v corveil >/dev/null 2>&1; then echo '{"status": "cli_missing"}'; elif ! corveil connect claude-code --help >/dev/null 2>&1; then echo '{"status": "cli_outdated"}'; else corveil connect claude-code disconnect 2>/dev/null; fi; true`
```

Tell the person, in one or two sentences, what changed and that their Corveil key is still active (they can revoke it under Settings > API Keys). If `removed` lists only `CORVEIL_URL`, Claude Code wasn't routed through Corveil, so any proxy settings of their own were left as they were.
