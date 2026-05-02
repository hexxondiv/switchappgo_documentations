# WS7: Frontend and Checkout Surface Alignment

## Status
Implemented for checkout and dashboard display compatibility.

Implemented behavior:
- Added `embedly.svg` and `embedly-icon.svg` gateway assets to both frontend asset bundles.
- Checkout provider selectors continue to use backend `gateway_code` values, so `embedly` renders through the same dynamic gateway-logo path as existing providers.
- Dashboard hosted-checkout bank-transfer selection now uses `virtual_accounts_provider` when present instead of hardcoded `monnify`, while preserving Monnify as the fallback for older hosted-link payloads.
- Dashboard hosted-checkout bank-transfer selection respects `is_bank_transfer_available` when the backend provides it, and still shows the legacy bank-transfer option for older payloads.
- Direct card charge provider enums were left unchanged; Embedly is exposed only through the bank-transfer/checkout-wallet surface for this release.

## Goal
Make Embedly visible and usable in frontend/checkout provider selection paths.

## Scope
- Gateway logo/assets
- Provider selection UI behavior based on `gateway_code`
- Display consistency in payment/transfer/transaction views

## Tasks
1. Add Embedly gateway logos/icons in expected asset paths.
2. Confirm provider selector UI renders Embedly in checkout/hosted flows.
3. Verify gateway-code-driven display components work with `embedly`.
4. Validate no regressions in direct card charge provider enums if unchanged.

## Deliverables
- UI asset additions
- Frontend compatibility updates
- UX verification checklist

## Implementation Notes
- Checkout app assets:
  - `switchapp-checkout/public/gateway-logos/embedly.svg`
  - `switchapp-checkout/public/gateway-logos/embedly-icon.svg`
- Dashboard app assets:
  - `switchapp-frontend-react/public/gateway-logos/embedly.svg`
  - `switchapp-frontend-react/public/gateway-logos/embedly-icon.svg`
- Dashboard hosted-payment-link DTO now accepts optional `virtual_accounts_provider` and `is_bank_transfer_available` fields from newer backend payloads.
- Checkout hosted-payment-link DTO allows `virtual_accounts_provider` to be `null`, matching defensive rendering already used in the checkout form.

## Verification Checklist
1. `switchapp-checkout`: `npm run build` completed successfully.
2. `switchapp-frontend-react`: `npm run build` completed successfully with existing lint/autoprefixer warnings.
3. Confirmed `directCardChargeProviders` remains unchanged.

## Dependencies
- WS6 support matrix updates.

## Done Criteria
- Merchant/user can select and complete Embedly-supported flows from UI where enabled.
