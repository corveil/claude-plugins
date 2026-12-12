---
description: Connect Claude Code to Corveil. Sign in in the browser (or start a free trial with --signup); new Claude Code sessions then go through Corveil with your own Claude login. Already using LiteLLM or another proxy? Add --no-gateway to keep it and connect only Corveil's MCP tools.
argument-hint: "[--signup] [--no-gateway | --force] [--url https://your-corveil-host]"
allowed-tools: Bash(corveil connect claude-code:*), Bash(command -v corveil), Bash(echo:*), Bash(true)
---

The Corveil plugin ran `corveil connect claude-code --detach $ARGUMENTS`. Its output:

```json
!`if ! command -v corveil >/dev/null 2>&1; then echo '{"status": "cli_missing"}'; elif ! corveil connect claude-code --no-gateway --help >/dev/null 2>&1; then echo '{"status": "cli_outdated"}'; else corveil connect claude-code --detach $ARGUMENTS 2>/dev/null; fi; true`
```

Tell the person what happens next in two or three short sentences, based on `status`:

- `proxy_detected`: nothing was changed, because Claude Code already sends its requests to another proxy, `proxy_host` (LiteLLM, for example). Explain that briefly and ask which they want:
  - **Keep that proxy** (recommended): connect only Corveil's MCP tools. Their requests keep going through `proxy_host`; if it has a Corveil integration (LiteLLM's Corveil callback, say), their sessions reach Corveil through that.
  - **Route through Corveil instead**: replace the proxy. Warn that if that proxy's key is in `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_API_KEY` or `ANTHROPIC_CUSTOM_HEADERS`, they should remove it.

  Then rerun with the Bash tool, keeping the arguments they gave and adding `--no-gateway` (keep) or `--force` (replace), for example `corveil connect claude-code --detach --no-gateway $ARGUMENTS`. Handle its output as described here, including `failed` from the sandbox.
- `pending`: a browser tab is open (or, if `browser_opened` is false, give them `authorize_url` to open on this machine). With `signup: true`, they sign up there and open the emailed link **in the same browser**. Say you will check once they are done, then run `corveil connect claude-code status --wait 2m` with the Bash tool, and repeat while it reports `pending`, up to about 30 minutes for a sign-up or 10 for a sign-in.
- `cli_missing` or `cli_outdated`: the Corveil CLI is not installed, or is too old to connect Claude Code. Give them `curl -sSL https://corveil.com/install.sh | sh` (macOS and Linux) or `irm https://corveil.com/install.ps1 | iex` (Windows PowerShell), offer to run it, then run `/corveil:connect` again.
- `failed` when `error` contains `operation not permitted` or `read-only file system`: Claude Code's sandbox is on, and it doesn't let commands write the Corveil CLI's sign-in (`~/.config/corveil`) or Claude Code's own settings (`~/.claude/settings.json`). Quote `error` exactly, say the sandbox blocked it and nothing was changed, and give them this to run in a regular terminal (outside Claude Code): `corveil connect claude-code`, followed by the arguments they gave and any `--no-gateway` or `--force` you added, without `--detach`. For example, `corveil connect claude-code --signup`. Tell them to start a new Claude Code session once it reports connected. Don't run it again yourself, with or without the sandbox: it can't work from here, so don't ask to turn the sandbox off.
- `failed` with any other `error`: quote `error` exactly and suggest running `/corveil:connect` again.
- `connected`: see below.

When it reports `connected`, say which organization it connected to and that the key is saved in the Corveil CLI profile (readable only by them). Then, by `mode`:

- `gateway`: the key is also in Claude Code's settings (readable only by them), and **new** Claude Code sessions go through Corveil using their own Claude login.
- `mcp_only`: Claude Code's requests still go where they did before (their own proxy, if any). Only Corveil's MCP tools are connected, in **new** Claude Code sessions.

Mention they can connect sources like Slack or GitHub at `<corveil_url>/ui/dashboard/corvus/sources`, and, in `gateway` mode, see their usage under Monitoring > Logs. Show any `warnings`.

Never print, echo or ask for an API key, token or password.
