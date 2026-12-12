# Corveil plugin for Claude Code

Start a Corveil free trial from Claude Code and see your own usage in Corveil
right away. The plugin is a thin wrapper around the `corveil` CLI's
`corveil connect claude-code`; all the logic lives in the CLI.

```text
/plugin marketplace add corveil/claude-plugins
/plugin install corveil@corveil
/corveil:connect --signup     # new to Corveil: sign up in the browser, open the emailed link in the same browser
/corveil:connect              # existing account: sign in in the browser
/corveil:connect --no-gateway # already using LiteLLM or another proxy: keep it, add Corveil's MCP tools
/corveil:status
/corveil:disconnect
```

Needs the Corveil CLI. If it is missing or too old, the commands say so and
give the install command (`curl -sSL https://corveil.com/install.sh | sh`, or
`irm https://corveil.com/install.ps1 | iex` on Windows).

What `/corveil:connect` does (via `corveil connect claude-code --detach`):

1. Opens the browser at Corveil's CLI sign-in (`--signup` starts at the
   free-trial sign-up page). Corveil returns to a listener on 127.0.0.1, so the
   browser must run on the same machine.
2. Saves a new API key ("CLI on <hostname>") to the Corveil CLI profile,
   `~/.config/corveil/config.json` (mode 0600), the same as `corveil login`.
   Signing in again from the same machine replaces that key.
3. Routes Claude Code through Corveil in **passthrough** mode: it writes
   `ANTHROPIC_BASE_URL`, `ANTHROPIC_CUSTOM_HEADERS: x-citadel-api-key: <key>` and
   `CORVEIL_URL` into the `env` of Claude Code's user settings
   (`~/.claude/settings.json`, made mode 0600 because it now holds the key; the
   original is kept as `settings.json.before-corveil`). Claude Code keeps using
   your own Claude login (subscription or `sk-ant-` API key) for the model;
   Corveil logs the requests and applies guardrails.

New Claude Code sessions then go through Corveil. The plugin's Corveil MCP
server uses the same key via `corveil connect claude-code mcp-headers`, and only
sends it to the Corveil that issued it.

## Two modes

| mode | command | Claude Code's requests | Corveil MCP tools |
|---|---|---|---|
| `gateway` (default) | `/corveil:connect` | go through Corveil | yes |
| `mcp_only` | `/corveil:connect --no-gateway` | stay where they were (your own proxy, or Anthropic) | yes |

**Already using a proxy?** If `ANTHROPIC_BASE_URL` already points somewhere
other than Corveil (a LiteLLM proxy, for example, set in Claude Code's settings
or your shell), `/corveil:connect` changes nothing and reports
`proxy_detected` with the proxy's host, before any browser opens. Then choose:

- `--no-gateway` keeps your proxy. Connect signs in and saves the key as
  above, but writes only `CORVEIL_URL` into Claude Code's settings;
  `ANTHROPIC_BASE_URL` and `ANTHROPIC_CUSTOM_HEADERS` stay exactly as they were.
  If your proxy has a Corveil integration (LiteLLM's Corveil callback, for
  example), your sessions reach Corveil through it.
- `--force` replaces your proxy and routes Claude Code through Corveil. If
  the proxy's key is in `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_API_KEY` or
  `ANTHROPIC_CUSTOM_HEADERS`, remove it, or Claude Code sends it to Corveil.

`--no-gateway` after a normal connect switches it to MCP only.
`/corveil:status` shows which mode is in effect.

`/corveil:disconnect` removes those settings. In `mcp_only` mode that is only
`CORVEIL_URL`, so your proxy settings stay as they were. The key stays active;
revoke it under People & Access > API Keys.

Claude Code CLI only (Desktop, claude.ai and Cowork don't run plugin commands
this way).

**Claude Code's sandbox:** with the sandbox on, commands can't write
`~/.config/corveil` or `~/.claude/settings.json`, so `/corveil:connect` and
`/corveil:disconnect` stop before changing anything and give you the command
to run in a regular terminal instead (`corveil connect claude-code`, or
`corveil connect claude-code disconnect`). Start a new Claude Code session
afterwards.
