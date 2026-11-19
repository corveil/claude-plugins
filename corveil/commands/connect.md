---
description: Connect Claude Code to Corveil. Sign in in the browser (or start a free trial with --signup); new Claude Code sessions then go through Corveil with your own Claude login.
argument-hint: "[--signup] [--url https://your-corveil-host]"
allowed-tools: Bash(corveil connect claude-code:*), Bash(command -v corveil), Bash(echo:*), Bash(true)
---

The Corveil plugin ran `corveil connect claude-code --detach $ARGUMENTS`. Its output:

```json
!`if ! command -v corveil >/dev/null 2>&1; then echo '{"status": "cli_missing"}'; elif ! corveil connect claude-code --help >/dev/null 2>&1; then echo '{"status": "cli_outdated"}'; else corveil connect claude-code --detach $ARGUMENTS 2>/dev/null; fi; true`
```

Tell the person what happens next in two or three short sentences, based on `status`:

- `pending`: a browser tab is open (or, if `browser_opened` is false, give them `authorize_url` to open on this machine). With `signup: true`, they sign up there and open the emailed link **in the same browser**. Say you will check once they are done, then run `corveil connect claude-code status --wait 2m` with the Bash tool, and repeat while it reports `pending`, up to about 30 minutes for a sign-up or 10 for a sign-in.
- `cli_missing` or `cli_outdated`: the Corveil CLI is not installed, or is too old to connect Claude Code. Give them `curl -sSL https://corveil.com/install.sh | sh` (macOS and Linux) or `irm https://corveil.com/install.ps1 | iex` (Windows PowerShell), offer to run it, then run `/corveil:connect` again.
- `failed`: quote `error` exactly and suggest running `/corveil:connect` again.
- `connected`: see below.

When it reports `connected`: say which organization it connected to, that the key is saved in the Corveil CLI profile and in Claude Code's settings (both readable only by them), and that **new** Claude Code sessions go through Corveil using their own Claude login. Mention they can see their usage under Monitoring > Logs, and connect sources like Slack or GitHub at `<corveil_url>/ui/dashboard/corvus/sources`. Show any `warnings`.

Never print, echo or ask for an API key, token or password.
