# LionsBot Claude plugins

Claude Code plugins published by the LionsBot mechanical team. Nothing here holds a key or a password:
each plugin uses **your own** hub login (one line after the install saves it) and signs in as you, so it can only do
what your account can.

| Plugin | What it does | Needs |
|---|---|---|
| `plm` | The LionsBot MCP (npm `plm-upload-mcp`): one install reads and writes the PLM, System Wiring Diagram, Astac, Loom, NEXUS and MOCS, with your rights in each app, plus the cross-app reads (`find`, `dossier`, `lookup`, …). | [Node.js](https://nodejs.org/en/download) 18+ |

## Install (Claude Code)

In a terminal:

```bash
claude plugin marketplace add benchy46/lionsbot-claude-plugins
claude plugin install plm@lionsbot
```

Or inside a Claude Code session, the same commands with `/plugin` (e.g. `/plugin install plm@lionsbot`).
In the Claude desktop app's **Code** tab: click **+** beside the prompt box > **Plugins** > **Add plugin**.

The install never asks for the login, and Claude Code skips a plugin's server until it has one. Save yours once
(run it again to change it), then restart Claude Code:

```bash
npx -y plm-upload-mcp@latest login
```

Update to the latest version: `claude plugin marketplace update lionsbot`.

`system-diagram` is retired: `plm` now reads datasheets and imports draw.io / Miro boards (Miro needs the plm
plugin's **Miro access token**, `/plugin` > Installed > plm > Configure options). Had it installed? `claude plugin uninstall system-diagram@lionsbot`.

Plugins run in Claude Code only (terminal, IDE, desktop Code tab), not in Claude Desktop chat or claude.ai.
Step-by-step pages: the hub's System Wiring Diagram > **MCP**, and the PLM's **PLM MCP** page.
