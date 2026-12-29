<p align="center"><img src="assets/nxtl-icon-dark-512.png" width="96" height="96" alt="NXTL eSIM"></p>

# NXTL eSIM Agent Skill & MCP Plugin

Ready-to-install agent skill (`SKILL.md`) and MCP plugin (`.claude-plugin` + `.mcp.json`) for the official remote [NXTL eSIM MCP server](https://github.com/nxtlsim/nxtl-esim-mcp) (`com.nxtlsim/esim`).

Give your AI assistant live travel mobile data rates across 180+ countries, trip data estimates, manufacturer-verified eSIM device compatibility checks, and optional OAuth 2.1 read access to your NXTL balance and usage.

## Included components

- **`.mcp.json`** — Remote Streamable HTTP connection to `https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp` (nothing to run locally, no API key required).
- **`.claude-plugin/plugin.json`** — Plugin manifest for Claude Code and compatible plugin registries.
- **`SKILL.md` & `skills/nxtl-esim/SKILL.md`** — Workflow instructions guiding AI agents across public travel-planning tools and OAuth-protected account tools.

## Quick install

### Claude Code (MCP + Plugin)

Connect the remote MCP server directly:

```bash
claude mcp add --transport http nxtl https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp
```

Or copy `skills/nxtl-esim` into your `.claude/skills/nxtl-esim` directory alongside `.mcp.json`.

### Other MCP clients (Cursor, VS Code, Windsurf, Cline)

Add the Streamable HTTP endpoint `https://nxtlsim.com/wp-json/nxtl-ai/v1/mcp` to your client's MCP configuration — see the [client setup guide](https://github.com/nxtlsim/nxtl-esim-mcp/blob/main/docs/clients.md).

## Capabilities

- **Public tools (no sign-in):** `nxtl_destination_rates`, `nxtl_trip_data_estimate`, `nxtl_device_check`, `nxtl_knowledge`, `nxtl_site_search`, `nxtl_site_page`, `nxtl_currencies`, `nxtl_support`.
- **Account tools (OAuth 2.1 read-only):** `nxtl_account_summary`, `nxtl_list_esims`, `nxtl_esim_status`, `nxtl_usage_history`, `nxtl_balance_activity`, `nxtl_orders`, `nxtl_usage_limits`, `nxtl_auto_topup_status`.
- **Prepared checkout links:** `nxtl_prepare_topup`, `nxtl_prepare_esim_purchase`, `nxtl_prepare_plan` (payments always happen on [nxtlsim.com](https://nxtlsim.com), approved by you; activation codes are never shared with assistants).

## Related NXTL resources

- [NXTL eSIM MCP server docs](https://github.com/nxtlsim/nxtl-esim-mcp) · [Official MCP Registry (`com.nxtlsim/esim`)](https://registry.modelcontextprotocol.io/v0/servers?search=com.nxtlsim/esim)
- [NXTL eSIM in Telegram (`@NXTLeSIMBot`)](https://github.com/nxtlsim/nxtl-telegram-bot) · [t.me/NXTLeSIMBot](https://t.me/NXTLeSIMBot)
- [Awesome eSIM](https://github.com/nxtlsim/awesome-esim)

## License

MIT — Maintained by NXTL, MB.
