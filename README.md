# BLMPay OpenAPI

> **API V1 deprecation notice:** BLMPay API v1 is legacy and is scheduled to be retired on **10 December 2026 at 23:59 EAT (final deadline; no further extensions)**. New integrations must use **API v2 HMAC**.

Official OpenAPI 3.1 specifications for BLMPay API v2 and legacy v1.

This repository is the public source of truth for BLMPay developer-facing endpoints, authentication, request/response schemas, webhooks, payment flows, payout flows, payment links, invoices and USDT APIs.

## Specifications

- `blmpay-v2.yaml` — current BLMPay API v2 OpenAPI 3.1 document.
- V2 Base URL: `https://pay.blmtec.co.tz/api/v2`
- V2 authentication: HMAC-SHA256 using public API key + HMAC secret + timestamp + nonce + SHA-256 body hash.
- `blmpay-v1.yaml` — legacy API v1 document retained only for migration until **10 December 2026 at 23:59 EAT (final deadline; no further extensions)**.

New integrations must use v2.
## Domain-bound API keys

BLMPay API keys may be restricted to an HTTPS integration domain. Browser requests can be identified through `Origin`/`Referer`. Server-to-server integrations using a domain-bound key must send:

```http
X-BLMPay-Origin: https://example.com
```

The host must match the integration domain saved on that API key. A mismatch may return `403 integration_domain_not_allowed`; a restricted key without an identifiable origin may return `403 integration_origin_required`.

Domain restriction remains enabled in API v2 as a secondary security control. Existing v1 keys remain usable only during the migration window.

## Security

Never commit live API keys, webhook secrets or merchant credentials to source control. Do not embed privileged merchant API keys in public browser bundles, APKs or IPAs. Keep privileged credentials on a secured backend and use idempotency keys for payment/payout creation.

SDKs:
- PHP: https://github.com/blmsoft/blmpay-sdk-php
- Node.js: https://github.com/blmsoft/blmpay-sdk-node
- Dart/Flutter: https://github.com/blmsoft/blmpay-sdk-flutter
- MCP: https://github.com/blmsoft/blmpay-mcp

Powered by BLMSoft.

## Static and Dynamic Outbound IP (API v2)

Choose Static Outbound IP for a fixed server IP, or Dynamic Outbound IP for serverless backends such as Supabase Edge Functions and Lovable integrations. Dynamic access must be enabled by BLMPay administration and individually approved by a Super Admin. It requires an approved HTTPS integration origin and HMAC credentials. Only collection:read and collection:create are permitted; payouts, recipient lookup, USDT and account-wide webhook changes are prohibited. Withdraw funds through the BLMPay dashboard. Never put the HMAC secret in frontend code, an APK or IPA. The API server enforces these restrictions; an SDK cannot grant additional scopes.

Send Authorization: BLMPay-HMAC <public_key> and the timestamp, nonce, signature and configured X-BLMPay-Origin headers over HTTPS. Do not follow redirects for signed requests: sign the exact transmitted path, query and raw UTF-8 body. If hmac_required occurs despite sending Authorization, check reverse proxy / Apache / PHP header forwarding; never switch to Bearer or disable TLS verification to work around it.
