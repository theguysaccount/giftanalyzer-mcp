# GiftAnalyzer MCP Server (Paid AI Gift Finder + HTTP x402)

[![Listed on MCPMails Open Directory](https://mcpmails.com/directory/badge/giftanalyzer.svg)](https://mcpmails.com/directory/giftanalyzer)

Remote **Streamable HTTP MCP** and **HTTP x402 (Base Mainnet USDC)** server for [GiftAnalyzer.com](https://giftanalyzer.com/) (*Santa as a Service*).

Give **Claude Code, Claude Desktop, OpenAI Codex, Cursor, Windsurf, Cline, Antigravity**, or any autonomous AI agent live social-profile gift research and real multi-shop gift curation across **eBay, Etsy, Open Library, and Amazon** — filtered by strict budget, currency, exclusions, and 2026 shipping deadlines.

- **Remote MCP Endpoint:** `https://giftanalyzer.com/mcp`
- **Pricing & Self-Serve Checkout:** [https://giftanalyzer.com/mcp-server](https://giftanalyzer.com/mcp-server)
- **Web App (Free):** [https://giftanalyzer.com/](https://giftanalyzer.com/)
- **x402 Discovery (`eip155:8453` Base USDC):** `https://giftanalyzer.com/.well-known/x402.json`
- **Official MCP Registry Name:** `com.giftanalyzer/giftanalyzer`

## Tools (8 Total: 5 Free + 3 Paid AI)

| Tool | Auth / Pricing | Description |
| --- | --- | --- |
| `giftanalyzer_get_pricing` | Free ($0) | Live plans, x402 USDC rates, AI model readiness, and connected shops |
| `giftanalyzer_browse_catalog` | Free ($0) | Preview up to 10 live listings from eBay, Etsy, Open Library + Amazon links |
| `giftanalyzer_check_shipping_deadline` | Free ($0) | Official 2026 holiday postal cutoffs (US, GB, CA, AU, DE, FR, IE, NZ) |
| `giftanalyzer_create_checkout` | Free ($0) | Generate a live 1-click Stripe Checkout URL + Base USDC invoice |
| `giftanalyzer_verify_payment` | Free ($0) | Verify Stripe `cs_live_...` or Base USDC `txHash` and mint a Bearer key |
| `giftanalyzer_analyze_profile` | **$0.25 USDC** or Pass | Gemini AI clue extraction from public Instagram, Pinterest, LinkedIn, X, TikTok & notes |
| `giftanalyzer_curate_gifts` | **$0.50 USDC** or Pass | End-to-end AI clue extraction + live multi-shop search & curated gift shortlist |
| `giftanalyzer_write_gift_notes` | **$0.15 USDC** or Pass | Generate 3 distinct, non-generic personalized gift card notes |

## Dual Payment Rails

1. **Stripe Checkout Passes (Instant Bearer API Key `gfa_live_...`):**
   - **Holiday Pass — $9 one-time** (50 paid AI calls, 30 days)
   - **Pro Agent Key — $29/month** (300 paid AI calls/mo, cancel anytime)
   - **Concierge Gift Dossier — $49 one-time** (150 paid AI calls, 90 days + VIP sourcing)
2. **HTTP x402 Pay-Per-Call (Base Mainnet USDC, zero signup):**
   - `POST https://giftanalyzer.com/api/x402/curate` — `$0.50 USDC`
   - `POST https://giftanalyzer.com/api/x402/analyze` — `$0.25 USDC`
   - `POST https://giftanalyzer.com/api/x402/notes` — `$0.15 USDC`
   - Network: `eip155:8453` (Base Mainnet) · Asset: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` (USDC) · PayTo: `0x9f4BD49640637AB7e7c157B0C6435620f1a75E7B`

## Quick Install

### Claude Code
```bash
claude mcp add --transport http giftanalyzer https://giftanalyzer.com/mcp
# Or with your paid Bearer key:
claude mcp add --transport http giftanalyzer https://giftanalyzer.com/mcp \
  --header "Authorization: Bearer YOUR_GFA_API_KEY"
```

### Claude Desktop / Cursor / Windsurf / Cline / Roo Code / Antigravity
```json
{
  "mcpServers": {
    "giftanalyzer": {
      "url": "https://giftanalyzer.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_GFA_API_KEY"
      }
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.giftanalyzer]
url = "https://giftanalyzer.com/mcp"
bearer_token_env_var = "GIFTANALYZER_API_KEY"
```

### VS Code Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "giftanalyzer": {
      "type": "http",
      "url": "https://giftanalyzer.com/mcp"
    }
  }
}
```

### Agent Skill (`skills.sh`)
```bash
npx skills add theguysaccount/giftanalyzer-mcp
```
