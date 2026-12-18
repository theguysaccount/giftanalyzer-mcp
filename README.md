# GiftAnalyzer MCP

[![Listed on MCPMails Open Directory](https://mcpmails.com/directory/badge/giftanalyzer.svg)](https://mcpmails.com/directory/giftanalyzer)

Find gifts from public profiles or shopping briefs.

Connect to `https://giftanalyzer.com/mcp` and call `tools/list` for schemas. `giftanalyzer_browse_catalog` previews up to five listings free. Pricing and shipping deadlines are also free. Each paid call costs one pass credit or the USDC amount below.

| Operation | MCP tool | USDC per call |
| --- | --- | ---: |
| `analyze` | `giftanalyzer_analyze_profile` | 0.25 |
| `curate` | `giftanalyzer_curate_gifts` | 0.50 |
| `notes` | `giftanalyzer_write_gift_notes` | 0.15 |

## Stripe passes

Choose a pass at https://giftanalyzer.com/mcp-server (1-click zero-login Stripe Checkout with Apple Pay, Link, or card) or pass a `plan` to `giftanalyzer_create_checkout`. Review the price and renewal terms before paying.

- `holiday_pass` costs $9 one-time for 50 calls in 30 days (zero auto-renewal).
- `pro_monthly` renews at $29 for 300 calls per month (cancel anytime).
- `concierge_dossier` costs $49 one-time for 150 calls in 90 days plus VIP sourcing.

Prefer a visual web shortlist first? Open [giftanalyzer.com](https://giftanalyzer.com/) for an instant zero-signup sample demo and 1-click shareable Gift Shortlist links.

Save the key and checkout ID shown on the return page. Use `Authorization: Bearer <key>` on paid MCP or HTTP requests. To restore access during your paid term, enter the checkout ID under [Already paid?](https://giftanalyzer.com/mcp-server#verify). Keep the key and checkout ID out of prompts and logs.

## Direct USDC payments

1. Request `GET https://giftanalyzer.com/api/x402/{operation}`. Automatic x402 settlement is unavailable. Use a personal wallet that supports `personal_sign` and sends USDC directly.
2. One payment covers one call within 30 days. Verify the network, asset, recipient and price in `directTransfer`. Send the exact USDC amount on Base mainnet in one transfer. Network fees are separate.
3. Replace `{tx_hash}` in `directTransfer.message` with the lowercase transaction hash. Sign only the resulting message with the sending wallet. Never share private keys or seed phrases.
4. Send the brief and proof to the paid tool using `payment_tx_hash` and `payer_signature`, or POST the JSON brief described in [OpenAPI](https://giftanalyzer.com/openapi.json) to the same URL you used in step 1 with headers `X-Base-Tx-Hash: <transaction hash>` and `X-Payer-Signature: <wallet signature>`.

If the server reports a pending payment, retry with the same proof. After a timeout, POST `operation`, `payment_tx_hash` and `payer_signature` as JSON to `/api/x402/verify`. Retry only when `usage.remaining` is 1. If `usage.remaining` is 0 or verification fails, contact hello@giftanalyzer.com with the transaction hash only. Never repeat a transfer to retry a call.

The payment ledger records transaction references, products and usage counts but excludes gift briefs.

## Quick Install

### Claude Code
```bash
claude mcp add --transport http giftanalyzer https://giftanalyzer.com/mcp
```

### Claude Desktop / Cursor / Windsurf / Cline / Roo Code / Antigravity
```json
{
  "mcpServers": {
    "giftanalyzer": {
      "url": "https://giftanalyzer.com/mcp"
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
