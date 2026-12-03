# Longbow Assistant plugin package

The Claude Code plugin for Longbow Assistant. It teaches Claude Longbow's rules and gives firm staff ready-made commands. It holds no case data and no secret; everything it reads comes through Longbow's Agent API as the signed-in person.

This folder is laid out as the root of the marketplace repository.

## What is in it

| Piece | Today |
|---|---|
| Skills | `sol-contract`, `case-status`, `wc-benefits`, `drafting-style`, `longbow-glossary` |
| Commands | `/longbow-assistant:morning-brief`, `/longbow-assistant:case-summary`, `/longbow-assistant:records-chase`, `/longbow-assistant:demand-readiness`, `/longbow-assistant:settlement-check`, `/longbow-assistant:intake-triage` |
| Agents | `researcher` (read only, allowed only the Longbow read tools), `drafter` (drafts a letter for one open case and, when the request says to, keeps it in Longbow for review; `save_draft` is its only write) |
| Connection | `.mcp.json`: the MCP address, with a personal token read from `LONGBOW_ASSISTANT_TOKEN` |

A command or agent lands only once every tool it needs exists. Each one opens with a `Longbow tools:` line naming them.

## Trying it

A person creates a personal token on My Settings in Longbow, then sets it and starts Claude Code with the plugin:

```powershell
$env:LONGBOW_ASSISTANT_TOKEN = "<the token>"
claude --plugin-dir plugins/longbow-assistant
```

On macOS or Linux the first line is `export LONGBOW_ASSISTANT_TOKEN=<the token>`. If the variable is not set, the connection does not work.

Never commit a token, and never put one in `.mcp.json`. Run `claude plugin validate .` after any change to a manifest.

## Publishing

Firms install from the marketplace repository, pinned to a signed commit, so a change reaches a firm only when Longbow moves the pin. Firm-wide rollout goes in the firm's managed settings through `extraKnownMarketplaces` and `enabledPlugins`.
