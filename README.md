<p align="center"><img src="assets/logo.png" width="96" alt="Amplevo"></p>

# Amplevo MCP server

**Get your brand recommended by AI.** Amplevo is a hosted MCP server for AI search visibility (GEO):

- **Find the pages AI cites.** For any buyer question ("best email marketing software"), see which articles, "best of" lists, YouTube videos and review sites ChatGPT, Perplexity, Gemini and Claude cite, and which already mention your brand.
- **Get mentioned on them.** Quote and book a brand mention on those pages, within the spending limits you choose.
- **Track your AI visibility.** Amplevo re-asks your questions every week on the four engines and reports how often each one names or cites you.

Remote server, nothing to install or run:

```
https://app.amplevo.com/api/mcp
```

Streamable HTTP. Sign in with OAuth (your client opens Amplevo, you pick permissions, brands and spending limits), or send an API key as `Authorization: Bearer amp_live_…`.

## Install

**Claude Code**

```bash
claude mcp add --transport http amplevo https://app.amplevo.com/api/mcp
```

Then run `/mcp` to sign in.

**Gemini CLI**

```bash
gemini extensions install https://github.com/moonappweb3/amplevo-mcp
```

**Cursor**: [Add to Cursor](https://cursor.com/en/install-mcp?name=amplevo&config=eyJ1cmwiOiJodHRwczovL2FwcC5hbXBsZXZvLmNvbS9hcGkvbWNwIn0=)

**VS Code**: [Add to VS Code](https://vscode.dev/redirect/mcp/install?name=amplevo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapp.amplevo.com%2Fapi%2Fmcp%22%7D)

**Claude (web / desktop)**: Settings → Connectors → Add custom connector → `https://app.amplevo.com/api/mcp`.

**Any other client**

```json
{
  "mcpServers": {
    "amplevo": { "type": "http", "url": "https://app.amplevo.com/api/mcp" }
  }
}
```

## Tools

| Tool | What it does |
|---|---|
| `list_workspaces` | Brands or clients this connection can use |
| `search_pages` | Pages AI engines cite, with bookable placements, price and turnaround |
| `get_listing` | One placement: type, price, turnaround, publisher rules |
| `get_visibility` | How often each engine names or cites your brand, overall and per week |
| `list_questions` | Tracked buyer questions with the latest answer per engine |
| `list_orders`, `get_order` | Placement orders and their status |
| `get_balance` | Funds and this connection's spending limits |
| `quote` | Lock a price for a placement (spends nothing) |
| `book` | Book a quote; money is held until the placement is verified live |
| `cancel_order` | Cancel before the publisher accepts |
| `track_question`, `untrack_question` | Add or remove a weekly tracked question |

Every tool has MCP annotations (read-only, destructive, idempotent), so clients can ask before spending.

## Example prompts

- "Which pages does Claude cite for *best email marketing software*, and which don't mention my brand yet?"
- "How often did AI mention my brand this month, per engine?"
- "Track *best AI search visibility tool* every week."

## Pricing

The account, API and MCP server are free. You pay for placements you book, and tracking beyond 5 questions. A test-money mode ($1,000 of test funds) lets you try booking without spending.

## Links

- Docs: https://amplevo.com/developers/mcp
- Website: https://amplevo.com
- Official MCP Registry: `com.amplevo/mcp`
- Support: hello@amplevo.com

This repository holds only client configuration. The server is hosted by Amplevo.
