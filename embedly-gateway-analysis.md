# Embedly Gateway Analysis for SwitchApp

## Scope
This document analyzes `https://developer.embedly.ng` and maps Embedly capabilities to the current SwitchApp gateway architecture, following existing gateway integration patterns (Paystack, Monnify, Squad, Zenith, Flutterwave).

Analysis date: **2026-04-23**

## Sources Reviewed
- https://developer.embedly.ng/
- https://developer.embedly.ng/api-reference
- https://developer.embedly.ng/api-reference/authentication
- https://developer.embedly.ng/api-reference/customers
- https://developer.embedly.ng/api-reference/Wallet
- https://developer.embedly.ng/api-reference/payout
- https://developer.embedly.ng/api-reference/checkout
- https://developer.embedly.ng/api-reference/webhooks

## SwitchApp Integration Baseline (Current Pattern)
SwitchApp already follows a reusable gateway integration model:

1. **Gateway identity and configuration**
- Gateway code constants and defaults (`PaymentGatewayCodes`)
- Gateway entity with API keys, webhook hash, supported countries/currencies/services
- Gateway seed helpers under `Data/SwitchAppCore.Data/DbSeeding/PaymentGateways`

2. **Gateway runtime service layer**
- One gateway service implementation per provider under `Services/Gateway.Services/PaymentGatewayServices/*`
- Common contract via `ISwAppPaymentGatewayService`
- Resolver-based runtime gateway selection (`GatewayResolverEngineService`)

3. **HTTP client and provider SDK/API binding**
- Named HTTP client accessor + service extensions per provider

4. **Webhook processing**
- Dedicated webhook service per provider with signature verification + requery pattern

5. **Supported gateway exposure to merchant and checkout flows**
- `SwAppSupportedGatewaysService` and merchant-facing services/controllers
- Frontend uses `gateway_code` and gateway logos dynamically

## Embedly Product and API Surface (Observed)

### Core API model
- Base WAAS endpoints:
  - Staging: `https://waas-staging.embedly.ng/api/v1`
  - Production: `https://waas-prod.embedly.ng/api/v1`
- Header auth: `x-api-key: {{API-KEY}}`

### Domain groups (visible in docs)
- Authentication
- Country
- Currency
- Customer
- Product
- ProductLimit
- Wallet
- WalletGroup

### Wallet capabilities
- Wallet creation and lookup by ID/account number
- Wallet-to-wallet transfers and transfer status checks
- Wallet history retrieval
- Wallet restriction endpoint
- Staging inflow simulation endpoint
- Open vs Closed wallet operating model
- Production profiling requirement for wallet behavior (open/closed)

### Payout capabilities
- Base URLs:
  - Staging: `https://payout-staging.embedly.ng/`
  - Production: `https://payout-prod.embedly.ng/`
- Endpoint set shown in navigation:
  - `GET Get Banks`
  - `POST Bank Account Name Enquiry`
  - `POST Inter Bank Transfer`
  - `GET Transaction Status Re-Query`

### Checkout capabilities
- Base URLs:
  - Staging: `https://checkout-staging.embedly.ng/`
  - Production: `https://checkout-prod.embedly.ng/`
- Temporary checkout wallets (single-purpose, 30-minute lifespan)
- Endpoint set shown in navigation:
  - `GET Get Organization Prefix Mappings`
  - `POST Create Checkout Wallet`
  - `GET Get checkout wallets`
  - `GET Get checkout wallet transactions`

### Webhooks
- Signature header: `x-embedly-signature`
- Verification approach: `sha512(payload, api_key)`
- Retry behavior documented as 5 delivery attempts total:
  - immediate, +5m, +5m, +1h, +4h
- Event families shown in docs/nav:
  - card transaction events
  - card management events
  - payout
  - inflow
  - checkout success

## Fit Assessment: Embedly vs SwitchApp Existing Gateway Contract

### Strong fit areas
1. **Auth and HTTP model**
- API key header auth aligns with existing gateway header-driven integrations.

2. **Transfers/payouts**
- Bank list, account name enquiry, transfer initiation, and requery map directly to existing bank transfer abstractions.

3. **Webhook model**
- Signature + async event callbacks align with current webhook-first reconciliation strategy.

4. **Checkout collection model**
- Temporary wallet checkout can map to SwitchApp hosted/checkout payment link flow with gateway-based selection.

5. **Wallet support**
- Wallet operations can map to current virtual account and top-up paths where gateway-backed accounts are used.

### Partial fit / design decisions needed
1. **Multi-base-url provider layout**
- Embedly uses separate service domains (WAAS, payout, checkout). Need provider client segmentation strategy under one gateway service.

2. **Customer/KYC as provider responsibility**
- Embedly exposes customer lifecycle and KYC tiering. SwitchApp already has its own merchant/customer models, so ownership boundaries must be explicit.

3. **Open vs Closed wallet profiling dependency**
- Operational dependency on external profiling introduces non-code go-live risk and feature gating requirement.

4. **Card APIs visibility**
- Card operations are visible in docs taxonomy/webhook events but endpoint-level detail is not yet fully captured in this pass.

5. **Idempotency contract**
- Docs mention idempotency conceptually; concrete request semantics/headers must be confirmed and standardized before production rollout.

## Gaps and Risks

### Technical risks
- Insufficient endpoint-level details for some sections from crawler-visible docs (notably some card/playground details).
- Potential payload/schema drift between docs and live/staging behavior.
- Need explicit mapping from Embedly statuses to existing SwitchApp transaction enums.

### Operational risks
- Profiling and compliance prerequisites may delay production switch-on.
- Webhook retry differences vs internal retry assumptions may create duplicate processing if idempotency controls are weak.

### Security/compliance risks
- Signature verification implementation must use exact raw body and constant-time compare to avoid bypass.
- API key handling and environment separation (test vs live) must be enforced per gateway settings and secret storage policy.

## Recommended Integration Boundaries in SwitchApp

1. **Phase 1 (recommended first release)**
- Payout operations
- Checkout wallet collection operations
- Webhook verification and event ingestion
- Requery + reconciliation flows

2. **Phase 2**
- Customer + Wallet management API surface where necessary for merchant-facing scenarios

3. **Phase 3**
- Card capabilities (after endpoint completeness and explicit business requirement)

## SwitchApp Components Likely Impacted

### Backend
- `DomainModels/SharedProject/Constants/SwitchApp/PaymentGatewayCodes.cs`
- `Data/SwitchAppCore.Data/DbSeeding/SeedPaymentGateways.cs`
- `Data/SwitchAppCore.Data/DbSeeding/PaymentGateways/*`
- `Services/Gateway.Services/PaymentGatewayServices/*` (new Embedly provider folder)
- `Services/Gateway.Services/Interfaces/ISwAppPaymentGatewayService.*`
- `Services/Gateway.Services/Helpers/WebhookVerificationHelpers.cs`
- `Services/Merchant.Services/SwAppSupportedServices/SwAppSupportedGatewaysService.cs`
- Merchant/Webhooks API startup registrations

### Frontend/Checkout
- Gateway logo/static asset folders (`public/gateway-logos`)
- Gateway selection and checkout provider display paths driven by `gateway_code`

## Conclusion
Embedly is a viable fit for SwitchApp’s current integration model, especially for payout, checkout wallet collection, and webhook-driven transaction finalization. The architecture can accommodate it with low conceptual friction because SwitchApp already uses resolver-based provider abstractions and per-gateway webhook handlers.

Key blockers before implementation start are endpoint-level contract finalization (especially card/idempotency specifics) and explicit production-operational prerequisites (profiling/compliance).
