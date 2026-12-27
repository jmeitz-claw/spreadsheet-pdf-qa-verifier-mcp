# Spreadsheet & PDF QA Verifier: agent integration kit

Verify AI-generated Excel (`.xlsx`) and PDF files before they reach a person. The checker recalculates formulas with LibreOffice, reports formula errors and print-layout problems, and checks PDFs for blank pages, corruption, password protection, and clipped content. It returns a JSON report with `status` of `pass`, `warn`, or `fail`, plus issue codes and the sheet/cell or page of each issue.

- Apify Store listing: https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier
- Actor: `balmy_carving/spreadsheet-pdf-qa-verifier` (Actor ID `FLCNQpBSk3R7mKmIu`)
- Pricing: https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier/pricing

This repository contains integration instructions and discovery files only. The checker itself runs on Apify.

## Office QA Suite

This checker is part of an Office QA Suite. Each checker takes one file per run, accepts a public HTTPS URL or base64, and returns a JSON `pass`, `warn`, or `fail` report.

| Format | Checker | Store listing | MCP endpoint |
| --- | --- | --- | --- |
| Spreadsheets and PDFs | Spreadsheet & PDF QA Verifier | https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier` |
| PowerPoint (`.pptx`) | PowerPoint Visual & Layout QA Verifier | https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/pptx-visual-layout-qa-verifier` |
| Word (`.docx`) | Word Visual & Layout QA Verifier | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |
| Charts (SVG, HTML, PNG) | Chart & SVG Visual Layout QA Checker ($0.04/chart) | https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/chart-svg-visual-layout-qa-verifier` |
| HTML email and newsletters | HTML Email & Newsletter Rendering QA Checker ($0.04/email) | https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/html-email-visual-layout-qa-verifier` |
| Contract bundles | Contract Bundle Consistency & Cross-Reference Auditor ($0.10/bundle, `contract-bundle` mode of the Word Actor) | https://apify.com/balmy_carving/docx-visual-layout-qa-verifier | `https://mcp.apify.com?tools=balmy_carving/docx-visual-layout-qa-verifier` |

Chart & SVG Visual Layout QA Checker costs $0.04/chart, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/chart-svg-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/chart-svg-visual-layout-qa-verifier-mcp).

Contract Bundle Consistency & Cross-Reference Auditor costs $0.10/bundle, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/contract-bundle-consistency-auditor`. [Starter kit](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp).

HTML Email & Newsletter Rendering QA Checker costs $0.04/email, plus the $0.00005 Actor start event. MCP server name: `io.github.jmeitz-claw/html-email-visual-layout-qa-verifier`. [Starter kit](https://github.com/jmeitz-claw/html-email-visual-layout-qa-verifier-mcp).

## Price per check

Pay-per-event. Platform usage costs are included in these prices.

| Event | Price | When it is charged |
| --- | --- | --- |
| `xlsx-checked` | $0.03 | Once per verified `.xlsx` workbook, after the report is saved |
| `pdf-checked` | $0.02 | Once per verified `.pdf` document, after the report is saved |
| `apify-actor-start` | $0.00005 | When the Actor starts (one event per GB of memory, minimum one) |

No per-file event is charged when the input is rejected as an unsupported type (`INPUT_UNSUPPORTED_TYPE`) or as too large (`INPUT_TOO_LARGE`), or when the run input is invalid and the run fails before a report is written. A file that is checked and found broken (for example a corrupt PDF reported as `PDF_UNREADABLE`) is a completed check and is charged.

## Endpoint

The checker is exposed through Apify's hosted MCP server, scoped to this one Actor:

```
https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier
```

- Transport: Streamable HTTP.
- Tool name: `balmy_carving--spreadsheet-pdf-qa-verifier`. The server also adds `get-actor-run`, `get-dataset-items`, `get-key-value-store-record`, and `abort-actor-run` when an Actor tool that starts a run is loaded.
- Authentication is required to run the Actor. Use either:
  - Apify OAuth sign-in, if your MCP client supports OAuth, or
  - the header `Authorization: Bearer <APIFY_TOKEN>`, where the token is your Apify API token or a prepaid, spend-capped token that an agent buys from Apify AGI (agentic payments, minimum $1, experimental).
- An unauthenticated request to this URL returns HTTP 401.

You can also call the default Apify MCP server at `https://mcp.apify.com` and run the Actor by name with `call-actor`.

## Cursor

Add to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` globally:

```json
{
  "mcpServers": {
    "spreadsheet-pdf-qa": {
      "url": "https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

If you prefer OAuth sign-in, omit the `headers` object. Apify's docs also offer an Apify plugin for the editor (`/add-plugin apify`), which connects to the full Apify MCP server rather than this Actor alone.

## Claude Desktop and claude.ai

Add a custom connector with the scoped URL:

1. Open **Customize**, then **Connectors** (in Claude Desktop: **Settings**, then **Connectors**).
2. Add a custom connector named `Spreadsheet & PDF QA` with the URL `https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier`.
3. Under **Sign-in method**, choose **OAuth** to sign in to Apify, or **API key** with **Authorization: Bearer** and paste your Apify API token.

Claude connects to remote MCP servers from Anthropic's cloud, so the server must be reachable on public HTTPS port 443. `mcp.apify.com` is.

## LangChain (Python, `langchain-mcp-adapters`)

```python
import os
from langchain_mcp_adapters.client import MultiServerMCPClient

client = MultiServerMCPClient(
    {
        "spreadsheet_pdf_qa": {
            "transport": "http",
            "url": "https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        }
    }
)
tools = await client.get_tools()
```

## CrewAI

```python
import os
from crewai import Agent
from crewai.mcp import MCPServerHTTP

agent = Agent(
    role="Document QA reviewer",
    goal="Check generated spreadsheets and PDFs before delivery",
    backstory="Reviews files produced by other agents.",
    mcps=[
        MCPServerHTTP(
            url="https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier",
            headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
            streamable=True,
        )
    ],
)
```

## Direct REST call

`POST /v2/actors/:actorId/run-sync-get-dataset-items` runs the Actor and returns its dataset items in the HTTP response. The response is HTTP 408 if the run exceeds 300 seconds.

```bash
curl -X POST \
  "https://api.apify.com/v2/actors/balmy_carving~spreadsheet-pdf-qa-verifier/run-sync-get-dataset-items" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"fileUrl": "https://example.com/reports/quarterly-budget.xlsx"}'
```

`https://example.com/...` is a placeholder. Use a public `https` link to your own file.

## Direct MCP call

```bash
# Example tools/call body. Send it only after the MCP initialize handshake,
# and include the Mcp-Session-Id header if the server returned one.
curl -X POST \
  "https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier" \
  -H "Authorization: Bearer <APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "balmy_carving--spreadsheet-pdf-qa-verifier",
      "arguments": {"fileUrl": "https://example.com/reports/quarterly-budget.xlsx"}
    }
  }'
```

The Actor tool returns the run's storage IDs, not the report itself. Read the report with `get-dataset-items` and the returned dataset ID, or with `get-key-value-store-record` for the `OUTPUT` key.

## Input

Provide exactly one of `fileUrl` or `fileBase64`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fileUrl` | string | none | Public `https` URL of an `.xlsx` or `.pdf` file. |
| `fileBase64` | string | none | Base64-encoded file content. Use instead of `fileUrl`. |
| `fileName` | string | none | Required with `fileBase64` to detect the file type, for example `report.xlsx`. |
| `checks` | array | all | Subset of `recalculate`, `formula_errors`, `print_layout`, `pdf_render`. |
| `maxBytes` | integer | `10485760` | Files larger than this are rejected with `INPUT_TOO_LARGE` for `fileBase64`, or fails the run uncharged on `fileUrl`. |
| `maxPages` | integer | `200` | PDFs with more pages are rejected with `INPUT_TOO_LARGE` for `fileBase64`, or fails the run uncharged on `fileUrl`. |
| `failOnWarnings` | boolean | `false` | If `true`, warnings make the status `fail`. |

## Output

One dataset item per checked file, also stored as the `OUTPUT` key-value record:

```json
{
  "reportVersion": "1.0",
  "engineVersion": "0.1.0",
  "status": "fail",
  "file": { "name": "xlsx_broken_formulas.xlsx", "type": "xlsx", "sha256": "<sha256>", "bytes": 5063 },
  "summary": { "errors": 6, "warnings": 0, "info": 0, "sheetsChecked": 1, "pagesChecked": null, "formulasChecked": 6 },
  "issues": [
    { "code": "XLSX_FORMULA_ERROR", "severity": "error", "location": { "sheet": "Errors", "cell": "B2" }, "detail": "Recalculated value is #DIV/0!", "formula": "=1/0" }
  ],
  "notChecked": ["macro execution", "content accuracy", "visual design quality"],
  "checksRun": ["recalculate", "formula_errors", "print_layout"],
  "runId": "<actor run id>"
}
```

A failed verification (`status: "fail"`) is still a successful run, because the report was produced. Read `status` in the report.

## Discovery files

- [`llms.txt`](llms.txt): short guide for AI agents.
- [`.well-known/agent-card.json`](.well-known/agent-card.json): A2A Agent Card describing this service, its access endpoints, prices, and input/output schema. [`.well-known/agent.json`](.well-known/agent.json) is the same file under the older name. These files are useful only when hosted at a domain you control.
- [`server.json`](server.json): metadata for the official MCP Registry, describing the remote Apify MCP endpoint above.

## Limits and notes

- Recalculation is LibreOffice-compatible and can differ from Microsoft Excel for some formulas. Print-layout, clipping, and blank-page checks are heuristics.
- Not checked: macro execution, content accuracy, and visual design quality.
- `fileUrl` must be public `https`. Private, loopback, and link-local hosts are rejected. Use `fileBase64` if you do not want the file downloaded from a URL.
- Do not send files containing secrets or personal data you are not allowed to share with a third-party service.
