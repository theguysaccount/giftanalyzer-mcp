---
name: giftanalyzer
description: Use GiftAnalyzer's paid remote MCP and HTTP x402 API (https://giftanalyzer.com/mcp) to check 2026 holiday shipping cutoffs, preview real shoppable gifts across eBay, Etsy, Open Library, and Amazon, analyze public social profiles via AI, curate budget-matched gift lists, and write personalized gift notes.
license: MIT
compatibility: Works with any Streamable HTTP MCP client (Claude Code, Claude Desktop, OpenAI Codex, Cursor, Windsurf, Cline, Antigravity) or HTTP x402 Base Mainnet USDC client.
metadata:
  author: GiftAnalyzer
  version: "1.0.0"
  homepage: https://giftanalyzer.com/mcp-server
  repository: https://github.com/theguysaccount/giftanalyzer-mcp
---

# GiftAnalyzer (Santa as a Service) — Paid MCP & HTTP x402 Skill

Use `https://giftanalyzer.com/mcp` to research thoughtful gifts from real social clues and pull real, in-stock listings from eBay, Etsy, Open Library, and country-matched Amazon search links.

## Free Tools (Zero Auth, $0)
- `giftanalyzer_get_pricing` — Check connected shops, AI status, Stripe pass prices, and x402 Base Mainnet USDC rates.
- `giftanalyzer_check_shipping_deadline` — Official 2026 holiday postal cutoffs for US, GB, CA, AU, DE, FR, IE, and NZ.
- `giftanalyzer_browse_catalog` — Preview up to 10 live listings from eBay, Etsy, Open Library, and Amazon search links filtered by budget and exclusions.
- `giftanalyzer_create_checkout` — Generate a 1-click Stripe Checkout URL and Base USDC quote (`holiday_pass` $9, `pro_monthly` $29/mo, `concierge_dossier` $49).
- `giftanalyzer_verify_payment` — Verify a Stripe `cs_live_...` session or Base USDC `0x...` transfer to mint a signed `gfa_live_...` Bearer API key.

## Paid AI Tools (Bearer API Key or HTTP x402 Base Mainnet USDC)
- `giftanalyzer_analyze_profile` ($0.25 USDC or Pass) — Extract structured wishes, recurring interests, and owned-item exclusions from public links and notes.
- `giftanalyzer_curate_gifts` ($0.50 USDC or Pass) — End-to-end profile analysis + live multi-shop search + strict budget/gender/deadline filtering + AI-curated shortlist with clue citations.
- `giftanalyzer_write_gift_notes` ($0.15 USDC or Pass) — Generate 3 distinct, non-generic gift card notes in the requested tone and language.

## Workflow
1. If shopping near a holiday, call `giftanalyzer_check_shipping_deadline` first.
2. Preview raw shop inventory for free via `giftanalyzer_browse_catalog`.
3. For AI clue extraction and curated picks, authenticate with `Authorization: Bearer gfa_live_...` (via `giftanalyzer_create_checkout` + `giftanalyzer_verify_payment`) or settle per call on Base Mainnet USDC (`eip155:8453`) via `POST https://giftanalyzer.com/api/x402/curate`.
