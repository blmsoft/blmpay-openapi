# BLMPay OpenAPI

> **API v1 retired:** The final cutoff was **10 December 2026 at 23:59 EAT**. Use API v2 with HMAC signing for all integrations.

Official OpenAPI 3.1 specifications for BLMPay API v2 and legacy v1.

This repository is the public source of truth for BLMPay developer-facing endpoints, authentication, request/response schemas, webhooks, payment flows, payout flows, payment links, invoices and USDT APIs.

## Specifications

- `blmpay-v2.yaml` — current BLMPay API v2 OpenAPI 3.1 document.
- V2 Base URL: `https://pay.blmtec.co.tz/api/v2`
- V2 authentication: HMAC-SHA256 using public API key + HMAC secret + timestamp + nonce + SHA-256 body hash.
- `blmpay-v1.yaml` — archived v1 specification for historical reference only.

New integrations must use v2.
## Domain-bound API keys

BLMPay API keys may be restricted to an HTTPS integration domain. Browser requests can be identified through `Origin`/`Referer`. Server-to-server integrations using a domain-bound key must send:

```http
X-BLMPay-Origin: https://example.com
```

The host must match the integration domain saved on that API key. A mismatch may return `403 integration_domain_not_allowed`; a restricted key without an identifiable origin may return `403 integration_origin_required`.

Domain restriction remains enabled in API v2 as a secondary security control.

## Security

Never commit live API keys, webhook secrets or merchant credentials to source control. Do not embed privileged merchant API keys in public browser bundles, APKs or IPAs. Keep privileged credentials on a secured backend and use idempotency keys for payment/payout creation.

SDKs:
- PHP: https://github.com/blmsoft/blmpay-sdk-php
- Node.js: https://github.com/blmsoft/blmpay-sdk-node
- Dart/Flutter: https://github.com/blmsoft/blmpay-sdk-flutter
- MCP: https://github.com/blmsoft/blmpay-mcp

Powered by BLMSoft.

## Static and Dynamic Outbound IP (API v2)

Choose Static Outbound IP for fixed server IPs, or Dynamic Outbound IP for approved serverless backends such as Supabase Edge Functions. Dynamic IP access requires Super Admin approval, API v2 HMAC credentials, and the approved HTTPS integration origin. Collection operations require the corresponding approved `collection:read` or `collection:create` scope. Do not use dynamic credentials for payouts, recipient lookup, USDT withdrawals or account-wide webhook administration. Confirm USDT deposit eligibility with BLMPay before integrating it; the API server enforces the scopes on the specific key. Manage withdrawals through the BLMPay dashboard. Keep HMAC secrets on your backend, never in browser or mobile app code.

Send `Authorization: BLMPay-HMAC <public_key>`, `X-BLMPay-Timestamp`, `X-BLMPay-Nonce`, and `X-BLMPay-Signature` over HTTPS. For a domain-bound server-to-server key, send `X-BLMPay-Origin` with the approved HTTPS integration URL; for Dynamic IP keys, this header is mandatory. Do not follow redirects for signed requests: sign the exact transmitted path, query and raw UTF-8 body. If hmac_required occurs despite sending Authorization, check reverse proxy / Apache / PHP header forwarding; never switch to Bearer or disable TLS verification to work around it.
