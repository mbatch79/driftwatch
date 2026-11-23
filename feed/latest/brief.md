# Driftwatch — Cycle 10 Breaking-Change Brief
_Generated 2026-11-23 01:44 UTC · window 60 days · 2 verified findings (2 breaking, 0 deprecation, 0 additive) · 0 rejected by WARDEN_

## Coverage
| Source | File | Before (commit · date) | After (commit · date) | Changed? |
|---|---|---|---|---|
| stripe | `openapi/spec3.json` | `bcfd59f4` · 2026-09-29 | `bcfd59f4` · 2026-09-29 | no |
| openai | `openapi.json` | `f437d0ec` · 2026-11-14 | `2a24deae` · 2026-11-21 | yes |
| twilio | `spec/json/twilio_api_v2010.json` | `68913624` · 2026-11-05 | `68913624` · 2026-11-05 | no |
| twilio | `spec/json/twilio_messaging_v1.json` | `68913624` · 2026-11-05 | `68913624` · 2026-11-05 | no |
| aws-sdk-js | `CHANGELOG.md` | `2b5baaed` · 2026-11-13 | `a13f8d79` · 2026-11-21 | yes |
| shopify-api-js | `packages/apps/shopify-api/CHANGELOG.md` | `1db24d0b` · 2026-11-06 | `c74ade0a` · 2026-11-19 | yes |

## Findings (WARDEN-verified)

### aws-sdk-js
- **BREAKING** · New changelog section '[3.1171.0](https://github.com/aws/aws-sdk-js-v3/compare/v3.1170.0...v3.1171.0) (2026-11-17)': * **client-controltower:** AWS Control Tower now reports source drift when an enabled baseline no longer matches the landing zone's configuration. ([a86aeb8](https://github.com/aws/aws-sdk-js-v3/commit/a86aeb8f53c3720fc7d8b80a78b9e3b3c1e7adf9)) _(keyword-classified from changelog; WARDEN verified the quote, not the semantics)_  
  locator `#[3.1171.0](https://github.com/aws/aws-sdk-js-v3/compare/v3.1170.0...v3.1171.0) (2026-11-17)` · introduced in `3cc0c0ec` (2026-11-17)

### openai
- **BREAKING** · Type changed on LiveSessionUsage.seconds: number -> integer  
  locator `/components/schemas/LiveSessionUsage/properties/seconds/type` · introduced in `fa361566` (2026-11-19)

## VAULT ledger
- Trailing 30-day revenue: $0.00 (seed mode)
- Cycle compute cap: $25.00 (frontier sub-cap $15.00)
- Cycle compute spend: $0.0000
- Operating mode: **NORMAL**
