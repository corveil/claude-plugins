# Corveil plugins for Claude Code

A Claude Code plugin marketplace from [Corveil](https://corveil.com).

| plugin | what it does |
|---|---|
| [`corveil`](corveil/) | Start a Corveil free trial (or sign in) from Claude Code, and route Claude Code through Corveil so your own usage shows up right away. |

## Install

In Claude Code:

```text
/plugin marketplace add corveil/claude-plugins
/plugin install corveil@corveil
```

Or from a terminal:

```bash
claude plugin marketplace add corveil/claude-plugins
claude plugin install corveil@corveil
```

Then:

```text
/corveil:connect --signup     # new to Corveil: start a free trial
/corveil:connect              # already have an account: sign in
/corveil:connect --no-gateway # already using LiteLLM or another proxy: keep it
/corveil:status
```

The plugin uses the [Corveil CLI](https://corveil.com/docs/cli). If it isn't
installed, or is too old, `/corveil:connect` tells you how to install it:

```bash
curl -sSL https://corveil.com/install.sh | sh        # macOS and Linux
irm https://corveil.com/install.ps1 | iex           # Windows PowerShell
```

See [`corveil/README.md`](corveil/README.md) for what the plugin changes on
your machine and how to undo it.
