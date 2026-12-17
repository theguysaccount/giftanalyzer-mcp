# Security Policy

## Reporting a Vulnerability

Please report security issues affecting `giftanalyzer.com`, `https://giftanalyzer.com/mcp`, or the HTTP x402 payment endpoints to **hello@giftanalyzer.com**.

## Security Guarantees

- Payment card information never passes through the MCP server; card, Apple Pay, and Link checkouts run strictly on Stripe Checkout (`checkout.stripe.com`).
- HTTP x402 payments settle directly to the published Base Mainnet treasury address (`0x9f4BD49640637AB7e7c157B0C6435620f1a75E7B`) via EIP-3009 facilitator settlement or on-chain ERC-20 `Transfer` receipt verification — zero private custody keys live on the server.
- GiftAnalyzer never bypasses logins or scrapes private social accounts; only public page previews and user-supplied descriptions/screenshots are processed.
- Bearer API keys (`gfa_live_...`) are HMAC-SHA256 signed server-side and verified with constant-time comparison (`timingSafeEqual`).
