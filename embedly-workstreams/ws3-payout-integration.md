# WS3: Payout Integration

## Status
Mostly implemented for Sterling/Embedly local NGN payouts.

Implemented code paths:
- Bank list: `GET /api/Payout/banks` mapped to `ViewBankDetailDto`.
- Account name enquiry: `POST /api/Payout/name-enquiry` mapped to `ResolveBankAccountResponseDto`.
- Transfer initiation: `POST /api/Payout/inter-bank-transfer` from `TransferToLocalBankAccountAsync`.
- Transfer requery: `GET /api/Payout/status/{transactionRef}` from `FetchTransfer`.

Conservative limits:
- Only Nigeria/NGN local bank payouts are enabled.
- International, inter-merchant, fee, FX, and non-payout APIs remain explicitly unsupported.
- Transfer submit success maps to `queued`; final success/failure must come from requery/webhook reconciliation.
- Runtime validation requires API key, source account number/name, NGN `currencyId`, destination details, positive amount, and immutable SwitchApp reference before submitting a payout.

Staging env created locally at `.local/embedly-staging.env` with:
- `SWITCHAPP_EMBEDLY_STAGING_SOURCE_ACCOUNT_NUMBER=9710027601`
- `SWITCHAPP_EMBEDLY_STAGING_SOURCE_ACCOUNT_NAME=SwitchApp`
- `SWITCHAPP_EMBEDLY_STAGING_NGN_CURRENCY_ID=fd5e474d-bb42-4db1-ab74-e8d2a01047e9`

The local staging env file is outside the nested git repositories and has owner-only permissions. Do not commit provider secrets.

## Goal
Enable payout operations through Embedly with resilient status updates.

## Scope
- Banks list, account name enquiry, transfer initiation, transfer requery.
- DTO mapping to existing transfer abstractions.
- Retry and reconciliation alignment.

## Tasks
1. Implement payout API methods in gateway service.
2. Map Embedly responses to `BankTransfer*` DTOs.
3. Apply consistent error mapping and retry policy.
4. Wire requery fallback where webhooks are delayed/missed.

## Deliverables
- Functional payout adapter in Embedly service
- Tests for success/failure/requery paths
- Mapping documentation

## Dependencies
- WS1 and WS2 completion.

## Done Criteria
- Staging payouts complete end-to-end with correct persisted transfer states.

Current gap:
- Staging payout initiation/requery still needs an end-to-end run from the app with runtime credentials loaded.
- Payout webhook mutation is now requery-driven; webhook payload fields are used only to match the payout and select the provider requery reference.
