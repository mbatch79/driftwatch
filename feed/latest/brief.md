# Driftwatch — Cycle 12 Breaking-Change Brief
_Generated 2026-12-07 02:34 UTC · window 60 days · 56 verified findings (3 breaking, 20 deprecation, 33 additive) · 0 rejected by WARDEN_

## Coverage
| Source | File | Before (commit · date) | After (commit · date) | Changed? |
|---|---|---|---|---|
| stripe | `openapi/spec3.json` | `bcfd59f4` · 2026-09-29 | `bcfd59f4` · 2026-09-29 | no |
| openai | `openapi.json` | `4f17927e` · 2026-11-27 | `d7c0e715` · 2026-12-05 | yes |
| twilio | `spec/json/twilio_api_v2010.json` | `68913624` · 2026-11-05 | `67eef840` · 2026-12-03 | yes |
| twilio | `spec/json/twilio_messaging_v1.json` | `68913624` · 2026-11-05 | `67eef840` · 2026-12-03 | yes |
| aws-sdk-js | `CHANGELOG.md` | `3fed5245` · 2026-11-29 | `55525194` · 2026-12-04 | yes |
| shopify-api-js | `packages/apps/shopify-api/CHANGELOG.md` | `c74ade0a` · 2026-11-19 | `15505548` · 2026-12-04 | yes |

## Findings (WARDEN-verified)

### openai
- **BREAKING** · Schema removed: provider  
  locator `/components/schemas/provider` · introduced in `11c1e5d9` (2026-12-03)
- **BREAKING** · Success response schema changed on GET /organization/costs: UsageResponse -> PublicOrganizationCostsResource  
  locator `/paths/GET /organization/costs/responses/schema` · introduced in `82697435` (2026-12-02)
- **BREAKING** · Success response schema changed on POST /organization/external_storage: ExternalStorageResponse -> ExternalStorageCreateResource  
  locator `/paths/POST /organization/external_storage/responses/schema` · introduced in `11c1e5d9` (2026-12-03)
- **DEPRECATION** · Property deprecated on BetaResponseProperties: prompt  
  locator `/components/schemas/BetaResponseProperties/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on RealtimeBetaResponseCreateParams: prompt  
  locator `/components/schemas/RealtimeBetaResponseCreateParams/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on RealtimeResponseCreateParams: prompt  
  locator `/components/schemas/RealtimeResponseCreateParams/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on RealtimeSession: prompt  
  locator `/components/schemas/RealtimeSession/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on RealtimeSessionCreateRequest: prompt  
  locator `/components/schemas/RealtimeSessionCreateRequest/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on RealtimeSessionCreateRequestGA: prompt  
  locator `/components/schemas/RealtimeSessionCreateRequestGA/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on RealtimeSessionCreateResponseGA: prompt  
  locator `/components/schemas/RealtimeSessionCreateResponseGA/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Property deprecated on ResponseProperties: prompt  
  locator `/components/schemas/ResponseProperties/properties/prompt/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: DELETE /evals/{eval_id}  
  locator `/paths/DELETE /evals/{eval_id}/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: DELETE /evals/{eval_id}/runs/{run_id}  
  locator `/paths/DELETE /evals/{eval_id}/runs/{run_id}/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: GET /evals  
  locator `/paths/GET /evals/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: GET /evals/{eval_id}  
  locator `/paths/GET /evals/{eval_id}/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: GET /evals/{eval_id}/runs  
  locator `/paths/GET /evals/{eval_id}/runs/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: GET /evals/{eval_id}/runs/{run_id}  
  locator `/paths/GET /evals/{eval_id}/runs/{run_id}/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: GET /evals/{eval_id}/runs/{run_id}/output_items  
  locator `/paths/GET /evals/{eval_id}/runs/{run_id}/output_items/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: GET /evals/{eval_id}/runs/{run_id}/output_items/{output_item_id}  
  locator `/paths/GET /evals/{eval_id}/runs/{run_id}/output_items/{output_item_id}/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: POST /evals  
  locator `/paths/POST /evals/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: POST /evals/{eval_id}  
  locator `/paths/POST /evals/{eval_id}/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: POST /evals/{eval_id}/runs  
  locator `/paths/POST /evals/{eval_id}/runs/deprecated` · introduced in `952409d5` (2026-11-30)
- **DEPRECATION** · Endpoint marked deprecated: POST /evals/{eval_id}/runs/{run_id}/cancel  
  locator `/paths/POST /evals/{eval_id}/runs/{run_id}/cancel/deprecated` · introduced in `952409d5` (2026-11-30)
- _33 additive changes (new endpoints/fields) — safe, omitted from brief; full list in findings.json_

## VAULT ledger
- Trailing 30-day revenue: $0.00 (seed mode)
- Cycle compute cap: $25.00 (frontier sub-cap $15.00)
- Cycle compute spend: $0.0000
- Operating mode: **NORMAL**
