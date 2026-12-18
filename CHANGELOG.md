# Changelog

## v1.1.1 — 2026-12-18

- Fixed `giftanalyzer_check_shipping_deadline` ISO date comparison (`YYYY-MM-DD`) so 2026 USPS/Royal Mail/Canada Post/AusPost cutoffs accurately flag passed standard shipping dates and recommend express shipping or Digital Unwrap Cards.
- Upgraded zero-login Stripe Checkout passes (`holiday_pass`, `pro_monthly`, `concierge_dossier`) with Apple Pay / Link support, guest `customer_creation`, and explicit Checkout trust terms (`custom_text`).
- Launched instant zero-signup web demos and shareable Gift Shortlist links (`/shortlist?list=...`) on `https://giftanalyzer.com`.

## v1.1.0 — 2026-12-18

- Each paid call uses one pass credit or one wallet-signed Base receipt. Rechecking a paid pass restores its remaining balance.
- Preview up to five shop listings free. AI matching requires payment. Automatic x402 settlement is unavailable.

## v1.0.0 — 2026-12-17
- Launched remote Streamable HTTP MCP server at `https://giftanalyzer.com/mcp` (MCP `2025-06-18` / `2025-03-26`) with 8 tools, 2 resources, and 2 prompts.
- Added paid AI gift intelligence tools gated by dual payment rails:
  - Stripe Checkout passes: Holiday Pass ($9 / 50 calls / 30 days), Pro Agent Key ($29/mo / 300 calls), Concierge Gift Dossier ($49 / 150 calls / 90 days).
  - HTTP x402 Base Mainnet USDC (`eip155:8453`) per-call autonomous settlement: `POST /api/x402/analyze` ($0.25), `/api/x402/curate` ($0.50), `/api/x402/notes` ($0.15).
- Published machine-readable discovery endpoints: `/server.json`, `/.well-known/mcp.json`, `/.well-known/mcp/server-card.json`, `/.well-known/x402.json`, `/openapi.json`, and `/llms.txt`.
