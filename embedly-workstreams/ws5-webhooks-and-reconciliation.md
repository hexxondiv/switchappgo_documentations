# WS5: Webhooks and Reconciliation

## Status
Implemented for Sterling/Embedly checkout/inflow reconciliation and conservative payout reconciliation.

## Goal
Process Embedly webhook events safely and idempotently.

## Scope
- Signature verification (`x-embedly-signature`, sha512).
- Event routing for payout/inflow/checkout (and card events as enabled).
- Deduplication and reconciliation updates.

## Tasks
1. Implement `EmbedlyWebhookService` and DTOs for event payloads.
2. Verify raw-body signatures with constant-time compare.
3. Add idempotency guard for duplicate webhook deliveries.
4. Wire webhook endpoints and startup registrations.
5. Ensure event failure retry and observability hooks are present.

## Deliverables
- Webhook service implementation
- Event handlers + dedupe strategy
- Runbook notes for webhook failures

## Implementation Notes
- Webhook service: `EmbedlyWebhookService`.
- Webhook DTOs: `EmbedlyVerifyHashDto`, `EmbedlyWebhookEnvelopeDto`.
- Webhook controller: `EmbedlyWebhooksController`.
- Routes:
  - `POST /api/v1/embedly-webhooks`
  - `POST /api/v1/embedly-webhooks/checkout`
  - `POST /api/v1/embedly-webhooks/inflow`
  - `POST /api/v1/embedly-webhooks/payout`
- Signature header: `x-embedly-signature`.
- Signature verification: HMAC SHA-512 over the exact raw body using the environment API key, with constant-time comparison. A `SHA512(rawBody + apiKey)` fallback is also accepted because the provider docs phrase the algorithm as `sha512(payload, api_key)`.
- Supported signature formats:
  - raw hex digest
  - `sha512={hexDigest}`

## Reconciliation Flow
1. Controller reads the raw request body once and passes it to `EmbedlyWebhookService`.
2. Service parses the event envelope and extracts likely transaction references recursively from `data`.
3. Service finds the SwitchApp transaction by `SwAppTxRef`, `StaticSwAppTxRef`, `Internal_GatewayTxRef`, `Internal_GatewayTxId`, or `ReservedVirtualAccountNumber`.
4. Service selects the correct test/live Embedly API key from `SwAppPaymentGateways`.
5. Service verifies `x-embedly-signature` with constant-time comparison.
6. Duplicate deliveries are dropped when the matching transaction is already successful, partial, pending, failed, refunded, or abandoned.
7. Non-terminal checkout/inflow events delegate to `EmbedlyPaymentGatewayService.VerifyFromReservedVirtualAccountTxsListBySwAppRef`, which requeries checkout wallet transactions and applies the business effect exactly once.

## Payout Reconciliation
- Payout webhooks are treated as signed reference notifications, not as the source of truth for final payout state.
- The service extracts likely payout references recursively from the webhook `data` payload, including `transactionRef`, `transactionReference`, `customerTransactionReference`, `reference`, `sessionId`, and `id`.
- If a SwitchApp payout reference is present, the service derives the payout clustering id and live/test mode from the reference.
- If only provider references are present, the service matches against stored provider transfer id, provider transfer reference, or provider session id.
- On match, the service verifies the signature with the payout's live/test Embedly API key, then requeries `GET /api/Payout/status/{transactionRef}` through `FetchTransfer`.
- Business mutation is driven only by the requery response:
  - `SUCCESS` or other success-like terminal status marks the provider transfer successful and enqueues payout settlement.
  - failed/reversed terminal status marks the provider transfer failed and queues the existing retry path while retry budget remains.
  - non-terminal status is logged and left queued for the next webhook or scheduled status check.
- Payout initiation stores provider transfer references on the payout record so provider-only webhook payloads can be matched later.

## Dedupe Strategy
- Primary durable idempotency is transaction-state based: once the transaction reaches a settled or pending-completion state, duplicate webhooks return `200 OK` with no additional business effect.
- Event keys are logged for observability using provider event/reference fields where present:
  - `eventId`
  - `transactionRef`
  - `transactionReference`
  - `customerTransactionReference`
  - `paymentReference`
  - `reference`
  - `sessionId`
  - `checkoutRef`
  - `walletNumber`
  - `id`
- If no provider reference exists, the service logs a SHA-256 hash of the raw body as the fallback event key.

## Failure and Retry Notes
- Missing or invalid signatures return `401`; Sterling/Embedly should retry according to its delivery schedule.
- Valid signed events with no matching transaction return a non-success response and are logged with trace context for support follow-up.
- Business exceptions return `422` from the controller, allowing provider retries while keeping the failure visible in logs.
- Payout events reconcile by provider requery. Payload fields are used only to find the payout and choose the requery reference.

## Dependencies
- WS1 schema confirmation.
- WS2 service bootstrapping.

## Done Criteria
- Duplicate webhook deliveries do not create duplicate business effects.
