# WS1: Sterling/Embedly Discovery and API Contract Finalization

## Status
Implemented as a contract baseline for WS2-WS5.

`Embedly` is the provider API/product name used in public documentation. Treat it as the Sterling gateway integration inside SwitchApp. Unless product decides otherwise, the external gateway code in SwitchApp remains `embedly` to match the implementation plan and rollout workstreams, while internal package/client naming can use the existing `sterling-dotnet` project.

## Goal
Lock Sterling/Embedly API contracts and behavior assumptions before coding.

## Source Baseline
- Provider docs version observed: `1.0.0-Beta`
- Analysis date: `2026-05-01`
- Primary docs:
  - `https://developer.embedly.ng/api-reference/authentication`
  - `https://developer.embedly.ng/api-reference/payout`
  - `https://developer.embedly.ng/api-reference/checkout`
  - `https://developer.embedly.ng/api-reference/Wallet`
  - `https://developer.embedly.ng/api-reference/customers`
  - `https://developer.embedly.ng/api-reference/webhooks`
  - `https://developer.embedly.ng/home/response`
- Existing SwitchApp analysis: `docs/embedly-gateway-analysis.md`

## Environment and Auth Contract
| Surface | Staging base URL | Production base URL | Auth |
| --- | --- | --- | --- |
| WAAS/customer/wallet | `https://waas-staging.embedly.ng/api/v1` | `https://waas-prod.embedly.ng/api/v1` | `x-api-key: {apiKey}` |
| Payout | `https://payout-staging.embedly.ng/` | `https://payout-prod.embedly.ng/` | `x-api-key: {apiKey}` |
| Checkout | `https://checkout-staging.embedly.ng/` | `https://checkout-prod.embedly.ng/` | `x-api-key: {apiKey}` |

Rules:
- Keep live and test API keys, organization IDs, source wallet/account numbers, prefix mapping IDs, and webhook secrets separate in gateway configuration.
- Do not commit any provider secret. The sample staging credentials shown in provider docs must not be used as application defaults.
- All JSON requests use `Content-Type: application/json`.
- Payout staging supports `stagingStatus` to simulate success/failure. Production requests must omit `stagingStatus`.

## API Contract Reference

### Payout
| Capability | Method and path | SwitchApp use | Request fields | Success response shape | Notes |
| --- | --- | --- | --- | --- | --- |
| Get banks | `GET /api/Payout/banks` | `GetBanksAsync` equivalent | None | `data[]` with `bankname`, `bankcode`; wrapper has `statusCode`, `code`, `message`, `succeeded` | Cacheable lookup. Map to `ViewBankDetailDto.BankName` and `BankCode`. |
| Account name enquiry | `POST /api/Payout/name-enquiry` | bank-account resolve | `bankCode` required, `accountNumber` required | `data.destinationBankCode`, `data.accountNumber`, `data.accountName` | Map to `ResolveBankAccountResponseDto`. Treat name mismatch/invalid account as business validation failure. |
| Inter-bank transfer | `POST /api/Payout/inter-bank-transfer` | `TransferToLocalBankAccountAsync` | `destinationBankCode`, `destinationAccountNumber`, `destinationAccountName`, `sourceAccountNumber`, `sourceAccountName`, `remarks`, `amount`, `currencyId`, `customerTransactionReference`; staging only: `stagingStatus` | `data` is provider `transactionRef`; `code` is usually `00`; `message` can be `Request is being processed.` | Persist both SwitchApp reference and provider `transactionRef`. Initial successful submit maps to queued/processing, not final success. |
| Transfer requery | `GET /api/Payout/status/{transactionRef}` | `FetchTransfer` / reconciliation | `transactionRef` path parameter | `data.status`, `data.transactionReference` | Use for webhook-missed recovery and unknown/processing states. |

Payout source funding:
- Transfers debit a Sterling/Embedly wallet account owned by the organization.
- Source account number/name must come from environment-specific gateway configuration or a wallet lookup, not from user input.
- Provider docs state interbank transfers usually take at least one hour; do not assume synchronous finality.

### Checkout Wallet Collection
| Capability | Method and path | SwitchApp use | Request fields | Success response shape | Notes |
| --- | --- | --- | --- | --- | --- |
| Get organization prefix mappings | `GET /api/v1/prefix-map` | bootstrap/config validation | Optional provider-side pagination/search parameters are undocumented in current contract | `data[]` with `id`, `secondaryPrefix`, `primaryPrefixId`, `organizationId`, `alias`, `organizationName`, `organizationIsActive`; `pagination` | Requires organization/admin access. Persist the selected `organizationPrefixMappingId` in gateway config. |
| Create checkout wallet | `POST /api/v1/checkout-wallet` | hosted checkout bank-transfer collection | `organizationId`, `expectedAmount`, `organizationPrefixMappingId` required; optional `expiryDurationMinutes`, `invoiceReference`, `description`, `currencyCode`, `customerEmail`, `customerName`, `metadata`, `splitType`, `incomeSplitConfig` | `data.id`, `walletNumber`, `organizationId`, `walletName`, `status`, `createdAt`, `expiresAt`, `reactivatedAt`, `expectedAmount`, `checkoutRef` | Default expiry is 30 minutes when omitted. Use SwitchApp checkout/payment reference as `invoiceReference`; store `checkoutRef`, wallet ID, wallet number, and expiry. |
| List checkout wallets | `GET /api/v1/checkout-wallet` | reconciliation/admin fallback | Provider docs show no required query fields; response is paginated | `data[]` with wallet fields, split config, wallet histories; `pagination` | Use sparingly for support/reconciliation, not primary transaction confirmation. |
| Get checkout wallet transactions | `GET /api/v1/checkout-wallet/{walletId}/transactions` | requery fallback for a wallet | `walletId` path parameter | wallet summary plus `walletHistories[]` and `transactions[]`; transaction includes `amount`, sender/recipient account details, `status`, `reference`, `sessionId`, `createdAt`, `completedAt` | Map completed transaction to SwitchApp successful payment only when amount/currency/reference match expectations. |

Checkout lifecycle:
- A checkout wallet is single-purpose and time-bound.
- Default lifespan is 30 minutes.
- Expected statuses observed: `Reactivated`, `Expired`, `Used`; transaction status observed: `Completed`.
- Expired unpaid checkout wallets should not be reused by SwitchApp unless a new provider response explicitly reactivates the same wallet for the same SwitchApp reference.

### Wallet and Customer
| Capability | Method and path | SwitchApp use | Request fields | Success response shape | Notes |
| --- | --- | --- | --- | --- | --- |
| Create individual wallet | `POST /wallets/add` | future reserved-wallet/top-up support | `customerId`, `currencyId`, `name` | `walletId`, `virtualAccount.accountNumber`, `virtualAccount.bankCode`, `virtualAccount.bankName`, `mobNum` | Provider returns Sterling virtual accounts; docs show bank code `232`. Store wallet/account details after creation. |
| Create corporate wallet | `POST /wallets/add-corporate` from docs index | future organization wallet support | Requires corporate customer context; exact request needs staging validation | wallet and virtual account details | Not required for initial payout/checkout release unless source wallet provisioning is in scope. |
| Get wallet by ID | `GET /wallets/get/wallet/{walletId}` | source/collection lookup | `walletId` path parameter | wallet balances, classification, currency, virtual account, customer type | Use for diagnostics and source account confirmation. |
| Get wallet by account number | `GET /wallets/get/account/{accountNumber}` from docs index | wallet/account lookup | `accountNumber` path parameter | wallet details | Confirm exact path in staging before implementation. |
| Get wallet by customer ID | provider docs index | customer-wallet lookup | `customerId` path/query parameter | wallet list/details | Future scope. |
| Wallet-to-wallet transfer | provider docs index | internal transfer/future scope | wallet source/destination and amount fields | provider transfer response | Not in initial release. |
| Wallet transfer status | provider docs index | internal transfer requery/future scope | provider reference | status response | Not in initial release. |
| Create/update/get customer | provider docs index | future customer ownership/KYC sync | individual and corporate customer profile fields | customer ID and KYC status | SwitchApp remains system of record for merchant/customer domain. Provider customer IDs are external identifiers only. |

Wallet/customer decisions:
- Initial release depends on existing Sterling/Embedly organization and source wallet configuration, not automated provider onboarding.
- Customer and KYC APIs are deferred unless checkout/payout staging proves they are mandatory for wallet creation or source funding.

### Webhooks
| Contract item | Decision |
| --- | --- |
| Method | Provider sends `POST` to configured SwitchApp webhook URL. |
| Signature header | `x-embedly-signature` |
| Signature algorithm | HMAC SHA-512 over the exact raw request body using the environment API key as secret; compare hex digest using constant-time comparison. |
| Success response | Return HTTP 200 after signature verification and durable idempotency capture. |
| Retry schedule | Provider attempts 5 total deliveries: immediate, +5 minutes, +5 minutes, +1 hour, +4 hours. |
| Dedupe key | Prefer provider event/transaction reference from payload. Fallback to `{event}:{transactionReference|paymentReference|reference|sessionId}:{amount}:{date}` if no event ID exists. |
| Supported initial event families | `payout`, `inflow`, `checkout success`. Card events are recognized but out of initial release scope. |

Known webhook payload fields:
- Card sample includes `event`, `data.sessionId`, `stan`, `rrn`, `debitAccountNumber`, `amount`, `currency`, `status`, `paymentReference`, `dateOfTransaction`.
- Inflow field table includes `AccountNumber`, `transactionReference`, `TransactionAmount`, `Fee`, `SenderName`, `SenderBank`, `DateOfTransaction`, `Source`, `Description`, and `DC`.
- Payout and checkout payload examples must be captured from staging delivery before WS5 is marked production-ready.

## Status Mapping

### Payout Statuses
| Sterling/Embedly status/code | Meaning | SwitchApp transfer status | Terminal | Action |
| --- | --- | --- | --- | --- |
| `CREATED` | payout record created | `queued`/processing | No | Persist provider reference and wait/requery. |
| `DEBIT_INITIATED` | wallet debit started | `queued`/processing | No | No user-visible success yet. |
| `DEBIT_SUCCESS` | source wallet debit completed | `queued`/processing | No | Await external transfer result. |
| `TRANSFER_INITIATED` | external transfer started | `queued`/processing | No | Await webhook/requery. |
| `TRANSFER_PROCESSED` | sent to NIBSS/payment processor | `queued`/processing | No | Continue reconciliation. |
| `Pending` | requery example status | `queued`/processing | No | Continue reconciliation. |
| `SUCCESS` / code `00` final status | payout completed | `success` | Yes | Mark transfer successful exactly once. |
| `FAILED` | payout failed at some stage | `failed` | Yes | Mark failed; trigger reversal/reconciliation if source debit already happened. |
| `01` status unknown | final state unknown | `queued`/processing | No | Requery later; alert if beyond SLA. |
| `09` processing | request still processing | `queued`/processing | No | Poll/requery with backoff. |
| `94` duplicate transaction | duplicate provider reference/request | Existing terminal state if found, otherwise `queued`/processing pending requery | Conditional | Requery by reference before creating a second transfer. |
| `96` system malfunction | provider/system failure | `queued`/processing if request acceptance unknown, otherwise `failed` | No/Yes based on provider reference | Requery when reference exists; retry only idempotently. |
| `97` timeout | provider timeout | `queued`/processing if request acceptance unknown | No | Requery by reference before retry. |

### Checkout Statuses
| Sterling/Embedly status | Meaning | SwitchApp transaction status | Terminal | Action |
| --- | --- | --- | --- | --- |
| wallet `Reactivated` | wallet active again for a checkout | `pending` | No | Update wallet expiry/reference. |
| wallet `Expired` | checkout wallet expired unpaid | `failed`/expired | Yes for that wallet | Expire checkout attempt; create a new wallet for retry. |
| wallet `Used` | wallet received payment | `pending` until transaction validated | No | Validate amount, currency, expected reference, then complete. |
| transaction `Completed` | checkout collection completed | `successful` | Yes | Apply payment once; close checkout attempt. |

### Inflow Statuses
| Payload signal | Meaning | SwitchApp status | Action |
| --- | --- | --- | --- |
| `DC = C` with valid amount/reference | credit into wallet/account | `successful` after validation | Apply idempotently to matching reserved wallet/top-up/checkout flow. |
| `DC = D` | debit | out of initial collection scope | Log and route to payout/card/internal transfer handler if needed. |

## Error Handling and Retry Matrix
| Category | Provider indicators | Retry? | SwitchApp handling |
| --- | --- | --- | --- |
| Auth/config error | HTTP `401`, missing/invalid API key | No | Fail fast; mark gateway config unhealthy; alert ops. |
| Permission/onboarding error | HTTP `403`, inactive organization/prefix/source wallet | No | Fail fast; block gateway enablement for merchant/environment. |
| Validation error | HTTP `400`, response codes `07`, `08`, `12`, `13`, `16`, `30` | No | Return validation failure to caller; do not retry. |
| Insufficient funds/limits | response codes `51`, `61`, `65` | No automatic retry | Mark failed or blocked; alert ops for source wallet funding/limit review. |
| Duplicate | response codes `26`, `94` | No blind retry | Requery by SwitchApp/provider reference and reconcile to existing record. |
| Unknown/processing | response codes `01`, `09`, status `Pending`, accepted transfer response with `data` reference | Requery, not duplicate submit | Persist provider reference; schedule reconciliation. |
| Provider unavailable/routing issue | HTTP `500`, response codes `68`, `91`, `92`, `96`, `97` | Yes, only when idempotency is preserved | Retry read operations; for transfers, requery first if a provider reference or customer reference exists. |
| Webhook signature failure | missing or mismatched `x-embedly-signature` | No | Return 401/400, log security event, do not process payload. |
| Webhook business failure | valid signature but matching transaction not found or validation mismatch | Provider retry may occur if non-200 | Store event in failed/dead-letter state and return according to WS5 recovery design. |

## Idempotency Standard
Outbound side effects:
- Use `customerTransactionReference` for payout transfers and populate it with the immutable SwitchApp transfer reference.
- Use `invoiceReference` for checkout wallets and populate it with the immutable SwitchApp checkout/payment reference.
- Do not send a second payout for the same SwitchApp transfer reference until requery confirms no provider record exists.
- Persist provider references immediately:
  - payout `transactionRef` from transfer response `data`
  - checkout wallet `id`
  - checkout `checkoutRef`
  - checkout `walletNumber`

Inbound webhooks:
- Verify signature against raw body before deserialization.
- Record a webhook event ledger entry before applying business effects.
- Unique key should be provider event/reference based, scoped by gateway code and live/test mode.
- Duplicate valid webhooks must return 200 after confirming the previous processing result.

## SwitchApp Mapping Decisions
- `BankTransferRequestDto.Reference` maps to Sterling/Embedly `customerTransactionReference`.
- `BankTransferRequestDto.BankCode` maps to `destinationBankCode`.
- `BankTransferRequestDto.AccountNumber` maps to `destinationAccountNumber`.
- `BankTransferRequestDto.AccountName` maps to `destinationAccountName`.
- `BankTransferRequestDto.Narration` maps to `remarks`.
- Source wallet account number/name must come from gateway configuration.
- `BankTransferResponseDto.Reference` remains the SwitchApp reference; provider transfer reference should be captured in the gateway/provider reference field where available.
- Checkout hosted-link reference maps to `invoiceReference`.
- Checkout `expectedAmount` is provider amount in NGN major units unless staging proves minor-unit behavior. Validate this explicitly before WS4 implementation.
- Currency requires provider `currencyId` for payout and `currencyCode` for checkout; WS2 must document how NGN maps to provider IDs.

## Open Questions and Provider Clarifications
| ID | Question | Owner | Blocks |
| --- | --- | --- | --- |
| WS1-Q1 | Confirm if payout `amount` is major-unit NGN or minor-unit kobo. Docs examples imply major units, but code must verify in staging. | Engineering + Sterling/Embedly | WS3 |
| WS1-Q2 | Confirm allowed values for payout `stagingStatus`. | Sterling/Embedly | WS3 tests |
| WS1-Q3 | Confirm production idempotency semantics for duplicate `customerTransactionReference`. | Sterling/Embedly | WS3 |
| WS1-Q4 | Confirm exact payout webhook payload and event name. | Sterling/Embedly | WS5 |
| WS1-Q5 | Confirm exact checkout success webhook payload and event name. | Sterling/Embedly | WS5 |
| WS1-Q6 | Confirm whether webhook signing secret is always API key or can be a separate dashboard secret. | Sterling/Embedly | WS5 |
| WS1-Q7 | Confirm checkout wallet create behavior when the same `invoiceReference` is reused after expiry or successful payment. | Engineering + Sterling/Embedly | WS4 |
| WS1-Q8 | Confirm checkout list query parameters for pagination/filtering. | Sterling/Embedly | WS4 support tooling |
| WS1-Q9 | Confirm currency ID for NGN in staging and production. Staging source wallet lookup for `9710027601` returned NGN `currencyId` `fd5e474d-bb42-4db1-ab74-e8d2a01047e9`; production NGN `currencyId` is stored on the Embedly payment gateway row as `LiveModeApiCurrencyId`. | Engineering + Sterling/Embedly | WS2/WS3 |
| WS1-Q10 | Confirm source wallet provisioning path and whether SwitchApp must create customers/wallets or receive pre-provisioned organization wallets. | Product/Ops + Sterling/Embedly | WS2/WS3 |

## Production Readiness Assumptions
- Sterling/Embedly production credentials are not available until required documents are uploaded and approved in the provider dashboard.
- Open/closed wallet profiling and compliance setup are operational prerequisites outside code.
- Webhook endpoint allow-listing and dashboard configuration must be completed per environment.
- Card APIs and card webhooks are out of initial release scope unless explicitly reprioritized.

## Done Criteria
- API contract reference captured: complete for payout and checkout, baseline for wallet/customer/webhooks.
- Status mapping table captured for payout, checkout, and inflow.
- Error handling and retry matrix captured.
- Idempotency standard captured for outbound calls and inbound webhooks.
- Open questions recorded for staging validation and provider clarification.
