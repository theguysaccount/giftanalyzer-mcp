---
name: giftanalyzer
description: Use GiftAnalyzer for public profile gift ideas, shopping briefs, free previews, gift notes and shipping deadlines.
license: MIT
compatibility: Works with any Streamable HTTP MCP client (Claude Code, Claude Desktop, OpenAI Codex, Cursor, Windsurf, Cline, Antigravity) or HTTP x402 Base Mainnet USDC client.
metadata:
  author: GiftAnalyzer
  version: "1.1.1"
  homepage: https://giftanalyzer.com/mcp-server
  repository: https://github.com/theguysaccount/giftanalyzer-mcp
---

# GiftAnalyzer MCP

Use free previews first. Ask before creating checkout, using a paid credit or sending money. Never display a key or request private wallet credentials.

Find gifts from public profiles or shopping briefs.

Connect to `https://giftanalyzer.com/mcp` and call `tools/list` for schemas. `giftanalyzer_browse_catalog` previews up to five listings free. Pricing and shipping deadlines are also free. Each paid call costs one pass credit or the USDC amount below.

| Operation | MCP tool | USDC per call |
| --- | --- | ---: |
| `analyze` | `giftanalyzer_analyze_profile` | 0.25 |
| `curate` | `giftanalyzer_curate_gifts` | 0.50 |
| `notes` | `giftanalyzer_write_gift_notes` | 0.15 |

## Stripe passes

Choose a pass at https://giftanalyzer.com/mcp-server or pass a `plan` to `giftanalyzer_create_checkout`. Review the price and renewal terms before paying.

- `holiday_pass` costs $9 for 50 calls in 30 days.
- `pro_monthly` renews at $29 for 300 calls per month.
- `concierge_dossier` costs $49 for 150 calls in 90 days.

Save the key and checkout ID shown on the return page. Use `Authorization: Bearer <key>` on paid MCP or HTTP requests. To restore access during your paid term, enter the checkout ID under [Already paid?](https://giftanalyzer.com/mcp-server#verify). Keep the key and checkout ID out of prompts and logs.

## Direct USDC payments

1. Request `GET https://giftanalyzer.com/api/x402/{operation}`. Automatic x402 settlement is unavailable. Use a personal wallet that supports `personal_sign` and sends USDC directly.
2. One payment covers one call within 30 days. Verify the network, asset, recipient and price in `directTransfer`. Send the exact USDC amount on Base mainnet in one transfer. Network fees are separate.
3. Replace `{tx_hash}` in `directTransfer.message` with the lowercase transaction hash. Sign only the resulting message with the sending wallet. Never share private keys or seed phrases.
4. Send the brief and proof to the paid tool using `payment_tx_hash` and `payer_signature`, or POST the JSON brief described in [OpenAPI](https://giftanalyzer.com/openapi.json) to the same URL you used in step 1 with headers `X-Base-Tx-Hash: <transaction hash>` and `X-Payer-Signature: <wallet signature>`.

If the server reports a pending payment, retry with the same proof. After a timeout, POST `operation`, `payment_tx_hash` and `payer_signature` as JSON to `/api/x402/verify`. Retry only when `usage.remaining` is 1. If `usage.remaining` is 0 or verification fails, contact hello@giftanalyzer.com with the transaction hash only. Never repeat a transfer to retry a call.

The payment ledger records transaction references, products and usage counts but excludes gift briefs.
