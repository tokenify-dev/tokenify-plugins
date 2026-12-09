# Tokenify plugins for coding agents

[![Tokenify MCP connector](https://glama.ai/mcp/connectors/dev.tokenify/tokenify/badges/score.svg)](https://glama.ai/mcp/connectors/dev.tokenify/tokenify)

Generate images and video without leaving Claude Code, Codex or Hermes Agent. Tokenify's hosted MCP
server quotes every generation before it runs, asks before anything at or above $1,
and your agent saves the results straight into your project. Sign in once in the
browser, then pay as you go. There's no subscription, and the balance never expires.

This repository is a plugin marketplace with one plugin, `tokenify`, and the same
plugin as an [Agent Plugins](https://agent-plugins.org) v1 package (`plugin.json`,
`mcp.json` and `skills/` at the root) for Hermes Agent. It has:

- **The Tokenify MCP server** (`https://api.tokenify.dev/mcp`), with these tools:
  - `list_models`, `estimate_cost`, `generate_image`, `generate_video`, `upscale_video`, `get_job`;
  - `upload_file` and `create_upload`, for reference images, videos and audio;
  - `get_balance` and `top_up`.
- **Three skills:**
  - `tokenify-media`: the core workflow (quote, confirm, generate, save into the project);
  - `product-shot`: landing-page heroes, social cards, app icons, product photos;
  - `video-ad`: short product videos and ads in 9:16, 16:9 or 1:1.

Models include Seedance 2.0 / 2.5, MiniMax H3 (with cheaper Economy variants) and
Seedream 5.0. See the [live catalogue and prices](https://www.tokenify.dev/pricing/).

## Install

### Claude Code

```text
/plugin marketplace add tokenify-dev/tokenify-plugins
/plugin install tokenify@tokenify
```

Or from a terminal:

```bash
claude plugin marketplace add tokenify-dev/tokenify-plugins
claude plugin install tokenify@tokenify
```

Start a new session and ask for an image. The first call opens a browser to sign in
and choose the project and its spending limits.

### Codex

```bash
codex plugin marketplace add tokenify-dev/tokenify-plugins
codex plugin add tokenify@tokenify
```

You can also install **Tokenify** from the Plugins directory in the Codex or ChatGPT
desktop app. On first use, sign in with `codex mcp login tokenify`, or with
**Authenticate** in the app.

To use only the MCP server from the Codex CLI:

```bash
codex mcp add tokenify --url https://api.tokenify.dev/mcp
codex mcp login tokenify
```

### Hermes Agent

```bash
hermes plugins install https://github.com/tokenify-dev/tokenify-plugins
hermes mcp add tokenify --url https://api.tokenify.dev/mcp --auth oauth
```

The first command installs the skills and declares the server; the second signs in
(run it in a real terminal: Hermes needs one for the browser sign-in, and it shows a box
to paste the sign-in URL into if your browser is on another device). Until you sign in,
calls to the server get 401. Without a browser, use a key with a daily budget instead:
`hermes mcp add tokenify --url https://api.tokenify.dev/mcp --auth header`.
More on the [Hermes Agent page](https://www.tokenify.dev/hermes-agent/).

### Every agent on this computer at once

Tokenify's [one-line installer](https://www.tokenify.dev/install.sh) (the command is on
any [model page](https://www.tokenify.dev/models/) under **Add to your agent**) adds the
server to Claude Code, Codex, Cursor, OpenCode, Kilo Code, OpenClaw and pi. It skips any
agent that already has `tokenify`, prints how to undo each change, and writes no key.
Read it before you run it.

### Skills only (any agent that reads skills)

```bash
npx skills add tokenify-dev/tokenify-plugins
```

The skills use the Tokenify MCP tools, so connect the MCP server too. Setup for other
agents is in the [MCP guide](https://www.tokenify.dev/docs/mcp/) and the agent pages
(Cursor, OpenCode and Kilo Code, OpenClaw, pi, Antigravity, Kimi Code, Qoder and the
claude.ai custom connector).

## How spending works

- The agent calls `estimate_cost` and tells you the price before each paid call.
- At or above the project's confirmation amount ($1 unless you change it), Tokenify
  refuses the call until the agent passes the price you agreed to.
- You can set a daily limit and choose which kinds of model each connection may use.
  You can also disconnect an agent at any time, from the console's **Agents** tab.
- When the balance runs low, `top_up` gives you a payment link. You pay in your
  browser, by card or crypto.

## What goes where

- There is no local code: the plugin is configuration and skills. Every tool call goes
  to Tokenify's hosted server at `api.tokenify.dev`, signed in as you.
- Prompts, and any image, video or audio you upload as a reference, are sent to
  Tokenify, which passes them to the model that runs the generation. The results come
  back as links that work for 7 days, and the agent downloads them into your project.
- Generations spend your Tokenify prepaid balance, in US dollars. Calls below the
  project's confirmation amount run without a further prompt from Tokenify; at or
  above it the server refuses until you agree to the price. A daily limit, if you set
  one, is enforced by the server.
- Sign-in tokens are kept by your agent's MCP client (Hermes stores them in its own
  profile). The plugin itself stores nothing and sends no telemetry.
- The tool list is served by the remote server at run time.

## Links

- [MCP guide](https://www.tokenify.dev/docs/mcp/) · [Pricing](https://www.tokenify.dev/pricing/) · [Claude Code](https://www.tokenify.dev/claude-code/) · [Codex](https://www.tokenify.dev/codex/) · [Hermes Agent](https://www.tokenify.dev/hermes-agent/)
- [Privacy](https://www.tokenify.dev/privacy/) · [Terms](https://www.tokenify.dev/terms/)
- Listed in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=dev.tokenify) as `dev.tokenify/tokenify`, and on [Glama](https://glama.ai/mcp/connectors/dev.tokenify/tokenify)
- Issues and requests: [GitHub issues](https://github.com/tokenify-dev/tokenify-plugins/issues)

## License

MIT
