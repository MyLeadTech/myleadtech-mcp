# Installing the MyLeadTech HVAC MCP server (for AI agents)

This is a **remote** MCP server. There is nothing to clone, build or run locally.

- Endpoint: `https://mcp.myleadtech.app/mcp/` (`https://agent.myleadtech.app/mcp/` remains active for backward compatibility only)
- Transport: Streamable HTTP
- Auth: OAuth 2.1 ("Sign in with MyLeadTech") or company API key (`mlt_np_...`) as `Authorization: Bearer <MYLEADTECH_API_KEY>`

## Steps

1. Ask the user for their MyLeadTech API key. If they have none, tell them to create one at https://web.myleadtech.app (a free sandbox of 100 units a month is included). Never invent a key.
2. Add the server to the client's MCP settings. For Cline (`cline_mcp_settings.json`):

   ```json
   {
     "mcpServers": {
       "myleadtech": {
         "type": "streamableHttp",
         "url": "https://mcp.myleadtech.app/mcp/",
         "headers": { "Authorization": "Bearer MYLEADTECH_API_KEY" },
         "disabled": false
       }
     }
   }
   ```

   Replace `MYLEADTECH_API_KEY` with the user's key.
3. Check the connection by calling `get_usage` (no arguments). It is not billed and returns the plan and units left. A `401` means the key is missing or wrong.

## Tools

11 tools on the hosted endpoint `https://mcp.myleadtech.app/mcp/`:
- 8 OEM manuals & account tools (scopes `knowledge.read`, `knowledge.answer`, `usage.read`; 0–1 unit): `resolve_equipment`, `search_hvac_documents`, `get_hvac_source`, `get_hvac_document_page`, `answer_hvac_question`, `lookup_fault_code`, `list_covered_brands`, `get_usage`.
- 3 Guided Diagnostics tools (scopes `agent.b2b`, `agent.b2c`; up to 10 units B2B N2 / 5 units B2C N1 per session, all turns included): `start_diagnostic_session`, `submit_diagnostic_turn`, `get_diagnostic_summary`.

Use 1-unit tools (`lookup_fault_code`, `search_hvac_documents`, `answer_hvac_question`) by default for single-turn questions and fault codes (offering guided diagnostics next when needed), and `start_diagnostic_session` for interactive step-by-step troubleshooting.

Note: the frozen local stdio server in this repository (frozen since 30/11/2026 — use the hosted server) only exposes the original 8 OEM manuals & account tools, while the hosted URL serves all 11. Billing, limits and errors: https://myleadtech.app/developers/docs ; install guide: https://myleadtech.app/developers/mcp ; Support Agents docs: https://myleadtech.app/developers/agents
