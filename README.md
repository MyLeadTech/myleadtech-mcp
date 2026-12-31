# MyLeadTech MCP

HVAC MCP server — fault codes, model lookup, cited OEM manual answers and guided diagnostics.

**Hosted server: `https://mcp.myleadtech.app/mcp/`** — one connector for all **11 tools** (8 OEM manuals & account tools + 3 Guided Diagnostics tools). Sign in with OAuth 2.1 ("Sign in with MyLeadTech") or use a company API key. Client setup: [Install](#install).

This repository holds the connection details and registry metadata for the hosted MyLeadTech MCP server; the server itself runs at the address above.

- **Endpoint:** `https://mcp.myleadtech.app/mcp/` (`https://agent.myleadtech.app/mcp/` remains active for backward compatibility only)
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 ("Sign in with MyLeadTech") or a company API key (`mlt_np_...`) from the [MyLeadTech dashboard](https://web.myleadtech.app), sent as `Authorization: Bearer <api_key>`. Scopes: `knowledge.read`, `knowledge.answer`, `usage.read`, `agent.b2b`, `agent.b2c`.
- **Brands served:** the top 50 US HVAC brands — full list: [myleadtech.app/brands](https://myleadtech.app/brands)
- **Contract:** `ar-00/1` (every response carries `contract_version` and the `MLT-Contract` header). Adding a field is not a breaking change; a breaking change ships as a new contract version with 12 months notice.
- **Server card:** `https://mcp.myleadtech.app/.well-known/mcp/server-card.json` (all 11 tools as in `tools/list`).
- **Plans:** Sandbox 100 free units a month; Builder 2,000 and Production 15,000 units a month per company ([pricing](https://myleadtech.app/pricing#api)). Equipment lookups, sources, pages, usage, clarifying questions and empty results don't count. Guided diagnostic sessions are capped at 10 units (B2B N2) or 5 units (B2C N1) per session, all turns included. A retried request with the same `operation_id` / idempotency key is never charged twice (keys kept 7 days).
- **Rate limits:** 60 searches and fault-code lookups, 30 answers per minute (per server instance). A refused call returns `rate_limited` with `retry_after_seconds` and is not charged.

## Tools (11 on hosted endpoint)

The hosted server at `https://mcp.myleadtech.app/mcp/` exposes **11 tools**: 8 OEM manuals & account tools plus 3 Guided Diagnostics tools.

| Tool | What it does | Parameters |
| --- | --- | --- |
| `resolve_equipment` | Lists the candidates of an ambiguous model, or turns a nameplate reference into brand and equipment and reports coverage (`covered`, `family_only`, `ambiguous`, `cited_only`, `not_covered`). `cited_only`: the catalogue does not list the reference but published documents cite it (`published_documents`); the other tools serve it from them. `not_covered`: no published document cites it. Not needed before `answer_hvac_question` or `lookup_fault_code`. Not billed. | `reference` (alias `model_reference`), `brand`, `market` (default `us`), `language` (default `en-US`) |
| `search_hvac_documents` | Finds passages and citations (document, page) in manufacturer documents. 1 unit when status is `ok`. | `question`, `brand`, `model_reference`, `fault_code`, `language`, `limit` (default 5), `max_chars`, `operation_id` |
| `get_hvac_source` | Returns a cited passage with bounded context (default 4,000 chars). Not billed. | `source_id`, `max_chars` (optional, 80–8,000, default 4,000) |
| `answer_hvac_question` | A written answer with page-level claims (`page_number`, `document_title`), `next_action`, a guarded one-sentence `summary` and a safety `notice`. 1 unit when status is `ok` (see below). | `question`, `brand`, `model_reference`, `fault_code`, `language`, `limit` (default 5), `audience`, `max_chars`, `operation_id` |
| `lookup_fault_code` | The published meaning of a fault code, quoted verbatim with its page. No generation. A missing brand returns a clarification and an unpublished code returns empty; neither is billed. `model_reference` may be a series name (`926TC`): it is read in the documents that cite it. 1 unit when status is `ok`. | `code`, `brand`, `model_reference`, `language`, `equipment_family` (optional), `operation_id` |
| `get_hvac_document_page` | Page or zone cited, as a PNG image. The PDF is not provided. Not billed. | `document_version_id`, `page_number`, `format` (`png` only), `region` |
| `list_covered_brands` | The brands whose manuals are published, with models, generic references and documents per brand (same data as `GET /v1/catalog/brands`). Not billed. | none |
| `get_usage` | Plan, monthly allowance, units used and remaining, and `window_end`. Not billed. | none |
| `start_diagnostic_session` | Starts an interactive guided HVAC diagnostic (B2B N2 technician, scope `agent.b2b`, capped at 10 units/session) or safe homeowner triage (B2C N1, scope `agent.b2c`, capped at 5 units/session). All turns included; safety stops are free. | `utterance` (required), `brand`, `model_reference`, `external_ticket_id`, `idempotency_key`, `tier` |
| `submit_diagnostic_turn` | Submits the next step answer (exactly one of `choice`, numeric `value` + `unit`, or free-text `utterance`) for an active diagnostic session. Scopes: `agent.b2b` / `agent.b2c`. Included in the session cap. | `session_id` (required), `choice` (`OK` \| `OUT_OF_RANGE` \| `OL` \| `IMPOSSIBLE`), `value`, `unit`, `utterance`, `measurement_index`, `turn_index` |
| `get_diagnostic_summary` | Finalizes a diagnostic session and returns the structured handoff summary (for B2C N1 sessions, internal `pro_triage_notes` are never exposed). Scopes: `agent.b2b` / `agent.b2c`. Not billed. | `session_id` (required), `outcome`, `external_ticket_id` |

- `operation_id` makes a retry replay the earlier result instead of charging again.
- `brand` takes the brand as printed on the nameplate or its slug, in any case: `Carrier`, `Armstrong Air`, `Day & Night`, `armstrong_air`.
- `model_reference` takes the model or series as read on the nameplate or named by the technician. Spaces and dashes are optional.
- `audience`: `technician` (default) or `homeowner`; for a homeowner, answers that touch refrigerant, electrical or gas work set `requires_qualified_technician`.
- `max_chars`: 80 to 3,200 characters per passage (default 480) on `search_hvac_documents` and `answer_hvac_question`, and 80 to 8,000 (default 4,000) on `get_hvac_source`. Truncated passages say so (`truncated`, `truncation_reason`).
- `answer_hvac_question` billing (since 2026-11-28): 1 unit when `status` is `ok`, whether the cited documentation is published for your exact unit or for its family; `limits` and each passage's `applicability` say which. `abstained`, `needs_clarification` and `empty` are not billed. Read `usage.debited` and `usage.units` to know what was charged.
- Errors carry `request_id`, `code`, `message` and, when they apply, `param`, `doc_url` and `retry_after_seconds` (same body over REST and MCP). Codes: https://myleadtech.app/developers/docs#errors

## Recommended agent flow

1. **Default to 1-unit tools for single-turn lookups**: send the question (or the code) with the `brand` and `model_reference` exactly as written on the nameplate to `answer_hvac_question`, `lookup_fault_code` or `search_hvac_documents`. No pre-check is needed; when in doubt, answer with 1 unit first and offer guided diagnostics next.
2. **Guided step-by-step troubleshooting**: call `start_diagnostic_session` (then `submit_diagnostic_turn` and `get_diagnostic_summary`) for interactive multi-step troubleshooting (up to 10 units B2B N2 / 5 units B2C N1 per session, all turns included).
3. **Ambiguous model**: an ambiguous (partial) `model_reference` is first searched in the question text (`missing` includes `model_reference_ambiguous` when passages are found). Only when nothing is found does the call return `needs_clarification` (`reason_code` `ambiguous_model`) with `choices`; `resolve_equipment` lists the same candidates (`coverage` is `ambiguous`, `missing` is `["disambiguating_suffix"]`). Ask the technician which one is on the nameplate. Never pick a suffix for them.
4. **Coverage check (optional)**: `resolve_equipment` says `cited_only` when the catalogue does not list a reference but published documents cite it (they are in `published_documents`; search, answers and `lookup_fault_code` serve them). `not_covered` means no published document cites it. `list_covered_brands` tells which brands are served.
5. **Read the status**, not just the HTTP code:

| What you sent | `search_hvac_documents` | `answer_hvac_question` | Billed |
| --- | --- | --- | --- |
| A model found in the published documents | `ok` with passages | `ok` with claims | see Tools |
| A model several units share | `ok` from text search (`missing` = `["model_reference_ambiguous"]`), or `needs_clarification` (`ambiguous_model`) with `choices` if nothing is found | same | 1 unit when `ok`, else no |
| A model no published document mentions | `empty`, `missing` = `["model_reference_unpublished"]` | `abstained`, `next_action` = `abstain` | no |
| A brand but no model or fault code anywhere | `needs_clarification`, `reason_code` = `missing_model_or_code` | same | no |

With only `brand` set, put the model in the question (`"How do I check the flame sensor on an A97US2VK furnace?"`): the answer comes from that brand's documents.

## Install

Create an API key in the [dashboard](https://web.myleadtech.app) first.

### Claude Code

```bash
claude mcp add --transport http myleadtech https://mcp.myleadtech.app/mcp/ --header "Authorization: Bearer YOUR_API_KEY"
```

Without `--header`, Claude Code can sign you in with your MyLeadTech account instead.

### Cursor

Paste into `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "myleadtech": {
      "url": "https://mcp.myleadtech.app/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### VS Code

Paste into `.vscode/mcp.json`:

```json
{
  "servers": {
    "myleadtech": {
      "type": "http",
      "url": "https://mcp.myleadtech.app/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Run it locally (stdio — legacy, frozen)

The repository also ships a frozen local stdio server. It calls the MyLeadTech REST API with your key; no manual or index is bundled in this repository.

**Tools (8 only):** this frozen local package only exposes the original **8 OEM manuals & account tools** (`resolve_equipment`, `search_hvac_documents`, `get_hvac_source`, `get_hvac_document_page`, `answer_hvac_question`, `lookup_fault_code`, `list_covered_brands`, `get_usage`). For all **11 tools** (including `start_diagnostic_session`, `submit_diagnostic_turn`, and `get_diagnostic_summary`), use the hosted server at `https://mcp.myleadtech.app/mcp/`. `lookup_fault_code` is on by default since 0.4.0; set `MYLEADTECH_ENABLE_LOOKUP_FAULT_CODE=0` to leave it out.

```bash
pip install .
MYLEADTECH_API_KEY=<your key> myleadtech-mcp
```

Optional: `MYLEADTECH_API_URL` (default `https://api.myleadtech.app`). Requires Python 3.10+.

Retries: a `429 rate_limited`, `503`, `504` or network timeout is retried up to 3 times, always with the same idempotency key, so the request is charged once. `quota_exceeded`, `not_entitled`, `conflict` and other 4xx are never retried. Errors read `<code>: <message> (request_id=...)`; quote the `request_id` to support.

### Other clients

Any MCP client that supports remote Streamable HTTP servers: endpoint `https://mcp.myleadtech.app/mcp/`, header `Authorization: Bearer <api_key>`.

## Example

Real production responses, captured on 2026-11-28 (the answers example after that day's billing change). "Shortened" means fields or list items left out; every value shown is exactly what the API returned, manual text included.

Step 1, `resolve_equipment` with `{ "reference": "27TPA836", "brand": "Carrier" }` (shortened: envelope fields left out):

```json
{
  "contract_version": "ar-00/1",
  "status": "ambiguous",
  "coverage": "ambiguous",
  "missing": [
    "disambiguating_suffix"
  ],
  "usage": {
    "operation": "resolve_equipment",
    "debited": false,
    "units": null,
    "remaining": null,
    "window_end": null
  },
  "brand": "carrier",
  "family": "27tpa8",
  "candidates": [
    {
      "reference": "27TPA824A**30*",
      "brand": "carrier",
      "product_id": "6b8f7619-ed54-4156-b2d7-9bdaa958c082",
      "coverage": "covered"
    },
    {
      "reference": "27TPA836A**30*",
      "brand": "carrier",
      "product_id": "079290b9-53f5-4463-b72f-893c8e6c60cc",
      "coverage": "covered"
    },
    {
      "reference": "27TPA848A**30*",
      "brand": "carrier",
      "product_id": "7ef6b207-67b2-4b99-aac4-3e087c8fba2e",
      "coverage": "covered"
    },
    {
      "reference": "27TPA860A**30*",
      "brand": "carrier",
      "product_id": "b7ae5a52-2747-4162-9baa-bf78888efd20",
      "coverage": "covered"
    }
  ]
}
```

The technician confirms the 36 model. Step 2, `answer_hvac_question` with:

```json
{ "question": "What refrigerant does it use?", "brand": "Carrier", "model_reference": "27TPA836A**30*" }
```

Response (shortened: 2 of the 4 claims; passages and envelope left out):

```json
{
  "contract_version": "ar-00/1",
  "status": "ok",
  "partial": true,
  "usage": {
    "operation": "answer",
    "debited": true,
    "units": 1.0,
    "remaining": 32.0,
    "window_end": "2026-12-01T00:00:00+00:00"
  },
  "next_action": "answer",
  "summary": "Refrigerant: Puron Advance™ (R-454B) Refrigerant.",
  "summary_source_ids": [
    "chunk:adda2215-c1f3-40bb-8bcf-90f447a8abcd"
  ],
  "answer": "It uses Puron Advance™ (R-454B) refrigerant.",
  "claims": [
    {
      "text": "Refrigerant: Puron Advance™ (R-454B) Refrigerant.",
      "source_id": "chunk:adda2215-c1f3-40bb-8bcf-90f447a8abcd",
      "page_number": 2,
      "document_title": "Product Data",
      "citation_window_id": "cw:chunk:adda2215-c1f3-40bb-8bcf-90f447a8abcd:p2:b315ddd46-7e9f-4e29-8289-82bac3292f99"
    },
    {
      "text": "For use with R-454B indoor units only.",
      "source_id": "chunk:197ae2c1-cf4e-48e9-aad0-ec75a0dcf59e",
      "page_number": 1,
      "document_title": "Installation Instructions",
      "citation_window_id": "cw:chunk:197ae2c1-cf4e-48e9-aad0-ec75a0dcf59e:p1:b59cf957d-4c75-40c8-929e-cbc18bafc2f3"
    }
  ],
  "limits": [
    "The passages identify the refrigerant as Puron Advance™ (R-454B) and note it is a flammable refrigerant requiring recovery equipment certified for flammable refrigerants; no additional refrigerant specifications are provided here.",
    "Applicability of a cited source is not established to your equipment (family_only).",
    "Cited sources are candidate documentation only; applicability to the requested equipment is not established."
  ]
}
```

`debited` is `true`: an `ok` answer costs 1 unit, even though the cited manuals cover the 27TPA8 family rather than this exact unit (`limits` and each passage's `applicability` say so). `abstained`, `needs_clarification` and `empty` are not billed. The cited page is available as a PNG image through `get_hvac_document_page`.

## Links

- Developer docs: https://myleadtech.app/developers/docs
- MCP guide: https://myleadtech.app/developers/mcp
- Support Agents docs: https://myleadtech.app/developers/agents
- REST OpenAPI spec: https://api.myleadtech.app/v1/openapi.json
- Site: https://myleadtech.app
- Get an API key: https://web.myleadtech.app

## Listings

[![M8ven Score](https://m8ven.ai/badge/mcp/myleadtech-myleadtech-mcp-80gruo?v=7788eff4930294da1b7424d406e89d3f)](https://m8ven.ai/mcp/myleadtech-myleadtech-mcp-80gruo?s=readme)

## License

MIT, for the files in this repository only (README and configuration). The MyLeadTech service and the manufacturer documents it cites are not covered.

## Local stdio package

> **FROZEN (30/11/2026): the local stdio package in this repository is frozen — no new features, not published to PyPI, no release planned.** Use the hosted server, `https://mcp.myleadtech.app/mcp/` (Streamable HTTP, OAuth 2.1 or API key in `Authorization: Bearer`). It is the reference implementation and the only one kept up to date — it serves all **11 tools** (8 OEM manuals & account tools + 3 Guided Diagnostics tools), whereas the frozen local stdio package only exposes the original 8 tools.
