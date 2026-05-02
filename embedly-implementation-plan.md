# Embedly Gateway Implementation Plan (SwitchApp)

## Objective
Integrate Embedly as a first-class payment gateway in SwitchApp, using existing gateway architecture and rollout discipline used for current providers.

## Guiding Principles
1. Reuse existing `ISwAppPaymentGatewayService` contract and gateway resolver flow.
2. Start with highest-value/lowest-risk slices (payout + checkout + webhooks).
3. Enforce idempotency and signature verification from day one.
4. Keep test/live isolation strict across config, credentials, and webhook secrets.
5. Ship behind gateway enablement flags and merchant-level toggle support.

## Delivery Phases

### Phase 0: Contract and readiness
- Confirm Embedly endpoint contracts for:
  - payout (`get banks`, `name enquiry`, `transfer`, `requery`)
  - checkout wallets (`create/list/list transactions`, prefix mappings)
  - webhook event payloads + signature headers
- Capture provider-specific status mappings (processing/success/failed/reversed/etc).
- Define idempotency standard for outbound calls and inbound webhook processing.
- Confirm production non-code prerequisites (profiling/compliance/onboarding constraints).

Exit criteria:
- Signed integration contract and payload examples in internal docs.
- Agreed status mapping table and error taxonomy.

### Phase 1: Provider bootstrap in backend
- Add `embedly` gateway code constant and defaults where needed.
- Add gateway seed helper and include in `SeedPaymentGateways`.
- Add Embedly gateway service scaffold under `Gateway.Services/PaymentGatewayServices/Embedly`.
- Add named HTTP client accessor/extensions (WAAS, payout, checkout clients).
- Register service via existing assembly scanning and startup pipeline.

Exit criteria:
- Service resolves via `GatewayResolverEngineService`.
- Environment-specific credentials load correctly.

### Phase 2: Payout integration
- Implement bank listing, account name enquiry, transfer initiation, transfer status requery.
- Map responses to existing bank transfer DTOs (`BankTransferRequestDto`, `BankTransferResponseDto`, etc).
- Integrate retries and safe failure categories (retryable vs non-retryable).
- Wire transfer lifecycle updates to existing background job reconciliation flow.

Exit criteria:
- Successful end-to-end payout in staging (initiate + requery + persisted status transition).

### Phase 3: Checkout wallet collection integration
- Implement checkout wallet creation and list/query capabilities.
- Map checkout wallet references to existing hosted link/checkout transaction references.
- Introduce expiry-aware handling (30-minute wallet lifecycle).
- Provide requery fallback for webhook-missed events.

Exit criteria:
- Hosted checkout can use Embedly collection flow in staging.

### Phase 4: Webhook ingestion and reconciliation
- Implement `EmbedlyWebhookService` with:
  - raw-body signature verification (`x-embedly-signature`, sha512)
  - event-type routing (payout/inflow/checkout/card events as enabled)
  - idempotent processing store (event key/reference dedupe)
- Wire webhook endpoints and startup registrations in webhooks API.
- Add dead-letter/retry observability for failed event processing.

Exit criteria:
- Duplicate webhook delivery produces exactly-once business effect.
- Failed webhook handling is visible and recoverable.

### Phase 5: Supported gateway exposure + UX alignment
- Ensure Embedly appears in supported gateways APIs only when supported/enabled.
- Add gateway visual assets and gateway code driven UI compatibility.
- Validate checkout and hosted link provider selector behavior.

Exit criteria:
- Merchant/admin flows can see and enable Embedly according to configuration.

### Phase 6: Testing, release hardening, and rollout
- Add unit tests for mappers, signature verification, and status mapping.
- Add integration tests against staging sandbox scenarios.
- Add smoke tests for:
  - payout success/failure/requery
  - checkout wallet create/expire/pay
  - webhook duplicate delivery
- Rollout strategy:
  - internal test merchants
  - pilot merchants
  - gradual expansion with monitoring

Exit criteria:
- Production readiness checklist signed.
- Controlled rollout completed with no unresolved P1/P2 incidents.

## Work Breakdown Summary
- **WS1** Discovery + API contract finalization
- **WS2** Provider bootstrap (code/config/DI)
- **WS3** Payout implementation
- **WS4** Checkout wallet implementation
- **WS5** Webhook + reconciliation implementation
- **WS6** Merchant settings/support matrix updates
- **WS7** Frontend/checkout exposure
- **WS8** QA, observability, and production rollout

## Non-Functional Requirements
- Signature verification on raw request body.
- Idempotency keys for outbound side effects and inbound webhook handling.
- Structured logs including gateway code, merchant ID, transaction references, provider reference.
- Metrics: success rate, requery rate, webhook retry count, duplicate-event drops, latency.
- Secrets from secure config source; no plaintext credentials in repo.

## Acceptance Criteria
1. Embedly can be resolved as a gateway and used for enabled flows.
2. Payout and checkout flows reconcile correctly through webhooks and requery fallback.
3. Merchant-facing status views and transaction timelines stay consistent with existing providers.
4. Feature can be toggled safely by environment and by merchant.
5. Runbook and on-call troubleshooting guidance are available before production rollout.

## Dependencies
- Embedly staging credentials and webhook endpoint allow-list.
- Confirmed webhook payload schemas and all relevant event names.
- Internal ops approval for profiling/compliance and go-live checks.

## Out of Scope for Initial Release
- Full card issuance/management lifecycle unless explicitly prioritized after endpoint deep-dive.
- Broad replacement of existing default gateway selection strategy.
