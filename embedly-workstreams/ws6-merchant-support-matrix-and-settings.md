# WS6: Merchant Support Matrix and Settings

## Status
Implemented for backend support queries and rollout seed metadata.

Embedly remains disabled by default at the global gateway flag level. Set `SWITCHAPP_EMBEDLY_IS_SWAPP_ENABLED=true` for seeded staging/pilot databases, or enable the gateway in database/admin configuration, before it appears in merchant-supported gateway responses.

Implemented behavior:
- Supported gateway queries now require the gateway and requested country support row to be supported and enabled.
- Checkout gateway queries only return gateways that support enabled bank-transfer style methods (`Transfer` or `Bank`), so Embedly is shown only for its temporary checkout wallet surface.
- Merchant global disabled-gateway settings continue to filter checkout gateway responses.
- Persistent DVA support remains limited to Monnify and Zenith; Embedly checkout wallets are not exposed as customer/merchant dedicated virtual accounts.
- Embedly seed metadata records NG/NGN support, bank/transfer payment methods, payment/payment-link/top-up/transfer/payout service capabilities, and no DVA support.

## Goal
Expose Embedly correctly in merchant-supported gateways and policy checks.

## Scope
- Supported gateways/countries/currencies inclusion.
- Merchant enable/disable behavior.
- DVA and service-specific support constraints.

## Tasks
1. Update supported-gateway queries and validations for Embedly.
2. Align country/currency/service capability flags in seed/config.
3. Review hardcoded gateway assumptions and defaults that require extension.
4. Validate merchant settings toggle behavior.

## Deliverables
- Updated support matrix behavior
- Merchant settings compatibility updates
- Regression checks for existing providers

## Dependencies
- WS2 gateway bootstrap.

## Done Criteria
- Embedly appears only where valid and enabled, without breaking existing gateways.
