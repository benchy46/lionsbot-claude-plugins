# system-diagram (retired)

> **Retired.** The `plm` plugin (the LionsBot MCP, npm `plm-upload-mcp` 2.1.0+) now does everything this plugin did:
> `ecdb_read_datasheet` + `ecdb_create_component` for datasheets, `diagram_import_drawio` / `diagram_import_miro` for
> boards. Install it and remove this one:
>
> ```bash
> claude plugin install plm@lionsbot
> npx -y plm-upload-mcp@latest login
> claude plugin uninstall system-diagram@lionsbot
> ```
>
> Miro import: set the plm plugin's **Miro access token** under `/plugin` > Installed > plm > Configure options.
> This plugin stays listed only so existing installs keep working until they are removed.
