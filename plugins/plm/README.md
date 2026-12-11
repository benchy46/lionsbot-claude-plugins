# plm: the LionsBot MCP

Claude Code plugin for the LionsBot MCP, the npm package
[`plm-upload-mcp`](https://www.npmjs.com/package/plm-upload-mcp). One install reads and writes every LionsBot app as
**you**, with **your rights in each app**:

| App | Reads | Writes | Who may write |
|---|---|---|---|
| PLM | SKU folders, metadata, BOMs | upload files, folders, components, uprev, approve legacy | PLM Permissions page |
| System Wiring Diagram | `diagram_read` | `diagram_create`, `diagram_edit`, `diagram_undo`, `diagram_save_version` | hub Permissions: Edit diagrams + Edit diagrams via Claude |
| Astac (the Electrical Component Database) | `find`, `dossier`, `lookup` | `ecdb_create_component`, `ecdb_update_component`, `ecdb_assign_id` | hub Permissions: Create components, Unlock components, Assign IDs |
| Loom | `loom_read` | `loom_edit_slides` | your Loom role: editor, admin or owner (same email as your hub login) |
| NEXUS | `find`, `lookup` | `nexus_save_connector`, `nexus_save_pcb_connector`, `nexus_set_mate` | your NEXUS role: editor, admin or owner (same email) |
| MOCS | `mocs_*` | `mocs_*` (models, views, metadata, BOM links) | any signed-in user |

The cross-app reads (`find`, `dossier`, `connections`, `robot`, `lookup`, `guide`, `file`) come from the read-only
unified MCP (mcp.mechanical.lionsbot.app), called with your own sign-in. PLM uploads read your SolidWorks STEP / PDF
exports straight off disk; an uprev whose drawing still shows the old SKU/REV stops and asks first.
It also imports a datasheet into Astac (`ecdb_read_datasheet`, then `ecdb_create_component`) and a draw.io or Miro
board as a new diagram (`diagram_import_drawio`, `diagram_import_miro`); it replaced the `system-diagram` plugin.
Miro needs the optional **Miro access token** (`/plugin` > Installed > plm > Configure options).

## Install

Needs [Node.js](https://nodejs.org/en/download) 18+. Windows only (it starts the server with `cmd /c npx`).

```bash
claude plugin marketplace add benchy46/lionsbot-claude-plugins
claude plugin install plm@lionsbot
npx -y plm-upload-mcp@latest login
```

The install itself never asks for the login, and Claude Code skips the PLM server until it has one: the third line asks
for your **PLM email and password** (your hub login, not your Google or Microsoft one), checks them and saves them
into the plugin. Run it again to change them, then restart Claude Code. Every upload is attributed to you.
In the desktop app's Code tab: + › Plugins › Add plugin › plm, then run the third line in a terminal and restart.
Added the server by hand before (`claude mcp add plm-upload …`)? Remove that copy:
`claude mcp remove plm-upload -s user`.

## Update

```bash
claude plugin marketplace update lionsbot
```

Then restart Claude Code. The server starts as `plm-upload-mcp@latest`, so each start picks up a new npm release
(an install from before the other apps were added gets them on its next restart, no step).
