# Rivus

Rivus builds an automated trading research platform: [rivus.global](https://rivus.global) (web chat at [app.rivus.global](https://app.rivus.global)).

## Rivus quant & MCP tools

- **[rivus-mcp-plugin](https://github.com/rivusglobal/rivus-mcp-plugin)** connects Claude Code, Cursor, Codex, ChatGPT, Gemini CLI, VS Code, Windsurf, OpenCode, and stdio MCP clients to the hosted Rivus MCP server (`https://mcp.rivus.global/mcp`). Run alpha research, ML research, strategy backtests with explicit costs and declared IS/OOS windows, and paper trading from your agent — MIT licensed, OAuth 2.1, no local API keys.
- **[strategy-audit](https://github.com/rivusglobal/strategy-audit)** lets you test any trading hunch on real historical daily data in 30 seconds — zero login, zero API keys. Enforces Bar T+1 open fills, explicit slippage & fees, chronological IS/OOS splits, and static lookahead checks, outputting a Gross-vs-Net Receipt Card (Terminal, Markdown, JSON, PNG) and a Claude Code / Cursor / Codex skill. MIT licensed.

## Open source developer tools

Tools we built for our own work with AI coding agents and large codebases. MIT licensed, local-first:

- **[code-strata](https://github.com/rivusglobal/code-strata)** draws a codebase's layers and every import that crosses its layer rules on one HTML page, checked on real open-source repos against their own rules. [Live demo](https://rivusglobal.github.io/code-strata/)
- **[micromanage-agents](https://github.com/rivusglobal/micromanage-agents)** shows where an AI coding agent session's time went as one zoomable HTML timeline (Claude Code, Codex, OpenCode). [Live demo](https://rivusglobal.github.io/micromanage-agents/)

Issues and discussions are open on each repo.
