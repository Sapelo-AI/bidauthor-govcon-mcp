# BidAuthor Public Government Contracting MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sapelo-ai-bidauthor-govcon-mcp-d91fc7fd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sapelo-ai-bidauthor-govcon-mcp-d91fc7fd)


**Live, zero-auth Streamable HTTP Model Context Protocol (MCP) server for US and Canadian government procurement intelligence.**

Query open federal, state, city, county, school, and utility bids, historical bid tabulations (every bidder, price, spread, and engineer estimate), contract awards, contractor win histories, expiring recompetes, set-aside markets, federal contract vehicles (GSA MAS, OASIS+, SEWP, 8(a) STARS III), Federal PSC codes, and primary-source 48 CFR FAR/DFARS rules directly from Claude, Cursor, Windsurf, ChatGPT, or custom agents.

- **Public MCP Endpoint (No API Key Required):** `https://api.bidauthor.com/mcp/public`
- **Transport:** Streamable HTTP (`POST` JSON-RPC 2.0, read-only public data)
- **Authenticated Workspace MCP (Proposals + Arthur):** `https://api.bidauthor.com/mcp` (OAuth 2.0 / Bearer)
- **Interactive Quick-Connect Page:** [bidauthor.com/agents](https://bidauthor.com/agents)
- **Open Data & Press Citation Hub (CC BY 4.0):** [bidauthor.com/research-data](https://bidauthor.com/research-data)

---

## Discovery Endpoints

| Artifact | URL |
| --- | --- |
| Official MCP Registry `server.json` | `https://api.bidauthor.com/.well-known/mcp/server.json` (`https://bidauthor.com/.well-known/mcp/server.json`) |
| Standard `.well-known/mcp.json` | `https://api.bidauthor.com/.well-known/mcp.json` (`https://bidauthor.com/.well-known/mcp.json`) |
| MCP Server Card (SEP-2127) | `https://api.bidauthor.com/mcp/public/server-card` |
| Public MCP Health Check | `https://api.bidauthor.com/mcp/public/health` |
| AI Catalog (`ai-catalog.json`) | `https://api.bidauthor.com/.well-known/ai-catalog.json` (`https://bidauthor.com/.well-known/ai-catalog.json`) |
| Google A2A Agent Card (`agent.json`) | `https://api.bidauthor.com/.well-known/agent.json` (`https://bidauthor.com/.well-known/agent.json`) |
| OpenAI Custom GPT / Connector OpenAPI | `https://api.bidauthor.com/api/public/openapi-gpt.json` |
| LLM Site Maps | `https://bidauthor.com/llms.txt` and `https://bidauthor.com/llms-full.txt` |

---

## Quick Connect

### Claude Code (CLI)

```bash
claude mcp add --transport http bidauthor-public https://api.bidauthor.com/mcp/public
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "bidauthor-public": {
      "url": "https://api.bidauthor.com/mcp/public"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`) and Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "bidauthor-public": {
      "type": "http",
      "url": "https://api.bidauthor.com/mcp/public"
    }
  }
}
```

### ChatGPT Connectors & Custom GPT Actions

- **MCP Connector URL:** `https://api.bidauthor.com/mcp/public` (authentication: None)
- **Custom GPT Actions OpenAPI 3.1 Schema:** `https://api.bidauthor.com/api/public/openapi-gpt.json`

### Raw Streamable HTTP / cURL (`tools/list` and `tools/call`)

```bash
# List all 16 live read-only tools
curl -sS -X POST https://api.bidauthor.com/mcp/public \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# Search open federal and SLED cybersecurity RFPs in Virginia due within 30 days
curl -sS -X POST https://api.bidauthor.com/mcp/public \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "search_open_bids",
      "arguments": {
        "query": "cybersecurity",
        "state": "VA",
        "due_within_days": 30,
        "limit": 5
      }
    }
  }'
```

### Python (Streamable HTTP with `httpx`)

```python
import httpx

ENDPOINT = "https://api.bidauthor.com/mcp/public"
HEADERS = {
    "Content-Type": "application/json",
    "Accept": "application/json, text/event-stream",
}

def call_tool(name: str, arguments: dict) -> dict:
    payload = {
        "jsonrpc": "2.0",
        "id": 1,
        "method": "tools/call",
        "params": {"name": name, "arguments": arguments},
    }
    resp = httpx.post(ENDPOINT, json=payload, headers=HEADERS, timeout=20.0)
    resp.raise_for_status()
    return resp.json()

result = call_tool("search_recompetes", {"state": "VA", "naics": "541512", "within_months": 12, "limit": 5})
print(result)
```

### TypeScript (`@modelcontextprotocol/sdk`)

```ts
import { Client } from "@modelcontextprotocol/sdk/client/index.js"
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js"

const transport = new StreamableHTTPClientTransport(
  new URL("https://api.bidauthor.com/mcp/public"),
)
const client = new Client({ name: "govcon-agent", version: "1.0.0" })
await client.connect(transport)

const tools = await client.listTools()
console.log(`Connected to ${tools.tools.length} BidAuthor public MCP tools`)

const response = await client.callTool({
  name: "get_far_reference",
  arguments: { part: "cmmc" },
})
console.log(response)
```

---

## All 16 Public Read-Only Tools

### Live Solicitations & Deadlines

| Tool | Purpose | Key Parameters |
| --- | --- | --- |
| `search_open_bids` | Search open federal, state, city, county, school, and utility RFPs, RFQs, and IFBs | `query`, `state`, `agency`, `naics`, `set_aside_only`, `due_within_days`, `posted_within_days`, `platform`, `sort`, `limit`, `offset` |
| `get_bid` | Read one open bid notice in full (dates, codes, documents, official link) | `bid_id` (required) |
| `get_state_bids` | Live state procurement dashboard with urgency counts, top agencies, and soonest-due bids | `state` (required) |
| `get_agency_profile` | Open bids, posting portals, and purchasing patterns for one government buyer | `agency` (required) |
| `search_deadlines` | Upcoming US bid deadlines closing in 72h, 7d, 14d, or 30d nationally or by state | `state`, `window` (`72h`/`7d`/`14d`/`30d`), `limit` |
| `get_data_status` | Live portal coverage, open counts per source platform, and freshness timestamps | *(none)* |

### Pricing, Bid Tabulations & Awards

| Tool | Purpose | Key Parameters |
| --- | --- | --- |
| `search_bid_results` | Search historical bid tabulations by keyword, state, agency, competing bidder, or NAICS | `query`, `state`, `agency`, `bidder`, `naics`, `min_bidders`, `limit`, `offset` |
| `get_bid_result` | Read full bidder pricing table (every rank, price, % above low, spread, engineer estimate, plan holders) | `slug`, `bid_id` |
| `search_awards` | Search awarded government contracts by keyword, awardee, agency, state, NAICS, value, or fiscal year | `query`, `awardee`, `agency`, `state`, `naics`, `min_amount`, `max_amount`, `fiscal_year`, `limit`, `offset` |
| `get_market_benchmarks` | Competition and pricing benchmarks (bidder density, low-to-second spread, estimate delta, award medians) | `state`, `agency`, `naics`, `category` |

### Contractors & Expiring Recompetes

| Tool | Purpose | Key Parameters |
| --- | --- | --- |
| `get_contractor_profile` | Contractor win history, total award value, tabulated win rate, top agencies, head-to-head competitors, and expiring incumbencies | `contractor`, `uei` |
| `search_recompetes` | Expiring contracts approaching recompete with incumbent, expiration date, estimated RFP window, and prior offers | `state`, `agency`, `naics`, `incumbent`, `within_months`, `min_amount`, `limit`, `offset` |

### Federal Programs, Vehicles, PSCs & FAR/DFARS Compliance

| Tool | Purpose | Key Parameters |
| --- | --- | --- |
| `get_set_aside_market` | Live bids, awards, recompetes, and eligibility rules for `8a`, `sdvosb`, `wosb`, `hubzone`, `small-business`, `veteran-owned`, `minority-dbe`, `full-and-open`, or `all` | `program` |
| `get_contract_vehicle` | Task-order volume, ceiling, top incumbents, ordering agencies, and recompetes for `gsa-mas`, `oasis-plus`, `sewp`, `cio-sp3`, `alliant`, `8a-stars-iii`, `polaris`, `seaport-nxg`, `t4ng`, `ites-3s`, `eagles`, `dod-idiq`, or `all` | `vehicle` |
| `get_psc_market` | Live open bids, awards, NAICS crosswalks, and top agencies for 4-character Federal PSC codes (`DA01`, `D302`, `D310`, `DJ01`, `R408`, `R425`, or `all`) | `code`, `limit` |
| `get_far_reference` | Primary-source 48 CFR FAR Parts 2 through 52 and DFARS 252.204-7012/7021 CMMC rules, statutory thresholds, and compliance checklists | `part`, `query` |

---

## Attribution & Open Data License

- Public aggregate benchmark datasets, statistical tables, and open CSV/JSON downloads at `https://api.bidauthor.com/api/public/*` are published under **CC BY 4.0** (attribution: `BidAuthor (https://bidauthor.com)`).
- Every MCP tool response returns canonical `https://bidauthor.com/...` URLs alongside official government notice links where available. Please preserve canonical BidAuthor links and `as_of` dates when citing outputs in AI assistants, research reports, or downstream apps.
- Public MCP reads public procurement records only and never accesses private organization workspaces.
