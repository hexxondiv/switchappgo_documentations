# WS2: Gateway Bootstrap and Configuration

## Status
Implemented as the Sterling/Embedly provider bootstrap. Runtime payout, checkout, and webhook behavior is intentionally left to WS3-WS5.

## Goal
Create Embedly as a resolvable SwitchApp gateway with secure environment configuration.

## Scope
- Gateway code constant, seed data, supported capabilities baseline.
- Gateway service scaffolding and HTTP clients.
- Dependency registration in startup and resolver ecosystem.

## Tasks
1. Add `embedly` code and default-selection implications.
2. Create seed helper for Embedly in payment gateway seeds.
3. Scaffold `EmbedlyPaymentGatewayService` implementing `ISwAppPaymentGatewayService`.
4. Add named clients for WAAS, payout, and checkout domains.
5. Validate resolver picks Embedly when requested.

## Deliverables
- New Embedly gateway entity seed path
- Service + client scaffolding merged
- Configuration keys documented

## Implementation Notes
- Gateway code: `embedly`
- Provider/service name: Sterling/Embedly
- Default gateway selection is unchanged; existing Monnify defaults remain in place until rollout explicitly promotes Sterling/Embedly.
- Gateway seed helper: `SwitchAppCore.Data.DbSeeding.PaymentGateways.EmbedlyPaymentGatewaySeedHelper`
- Gateway service shell: `Gateway.Services.PaymentGatewayServices.Embedly.EmbedlyPaymentGatewayServices.EmbedlyPaymentGatewayService`
- HTTP clients:
  - `EmbedlyWaasHttpClient` -> `https://waas-staging.embedly.ng/api/v1`
  - `EmbedlyPayoutHttpClient` -> `https://payout-staging.embedly.ng/`
  - `EmbedlyCheckoutHttpClient` -> `https://checkout-staging.embedly.ng/`

## Local/Secret Configuration Keys
Do not commit provider credentials. Set these through environment variables, user secrets, or deployment secrets:

| Key | Use |
| --- | --- |
| `SWITCHAPP_EMBEDLY_STAGING_API_KEY` | Staging `x-api-key`; maps to SwitchApp test/live secret key slots in non-production seeds. |
| `SWITCHAPP_EMBEDLY_STAGING_ORGANIZATION_ID` | Staging organization ID; maps to SwitchApp public key slots until provider-specific columns exist. |
| `SWITCHAPP_EMBEDLY_STAGING_PREFIX_MAPPING_ID` | Checkout organization prefix mapping ID; maps to SwitchApp encryption key slots until provider-specific columns exist. |
| `SWITCHAPP_EMBEDLY_STAGING_SOURCE_ACCOUNT_NUMBER` | Optional source wallet account number for payout staging. |
| `SWITCHAPP_EMBEDLY_STAGING_SOURCE_ACCOUNT_NAME` | Optional source wallet account name for payout staging. |
| `SWITCHAPP_EMBEDLY_STAGING_PAYOUT_STATUS` | Optional staging-only payout simulator status; production requests omit this value. |
| `SWITCHAPP_EMBEDLY_STAGING_MERCHANT_NAME` | Optional display name for seeded Sterling/Embedly wallet details. |
| `SWITCHAPP_EMBEDLY_IS_SWAPP_ENABLED` | Optional rollout switch for seeded databases. Defaults to `false`; set to `true` only for staging/pilot environments where Embedly should appear in supported gateway APIs. |

Production credentials remain blank from seed data and must be populated through secure runtime/database configuration after Sterling/Embedly production onboarding. Sterling/Embedly NGN currency ids are stored on the `SwAppPaymentGateways` row in `LiveModeApiCurrencyId` and `TestModeApiCurrencyId`; they are not read from environment variables.

## Dependencies
- WS1 contract outputs.

## Done Criteria
- Embedly resolves successfully in dev/staging and reads credentials by environment.
