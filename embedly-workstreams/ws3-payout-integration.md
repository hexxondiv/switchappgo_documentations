# WS3: Payout Integration

## Status
Code-complete for Sterling/Embedly local NGN payouts. Staging credential-backed execution remains pending.

Implemented code paths:
- Bank list: `GET /api/Payout/banks` mapped to `ViewBankDetailDto`.
- Account name enquiry: `POST /api/Payout/name-enquiry` mapped to `ResolveBankAccountResponseDto`.
- Transfer initiation: `POST /api/Payout/inter-bank-transfer` from `TransferToLocalBankAccountAsync`.
- Transfer requery: `GET /api/Payout/status/{transactionRef}` from `FetchTransfer`.

Conservative limits:
- Only Nigeria/NGN local bank payouts are enabled.
- International, inter-merchant, FX, and non-payout APIs remain explicitly unsupported.
- Transfer submit success maps to `queued`; final success/failure must come from requery/webhook reconciliation.
- Runtime validation requires API key, source account number/name, NGN `currencyId`, destination details, positive amount, and immutable SwitchApp reference before submitting a payout.
- Provider wrapper mapping now honours explicit `succeeded`/`success` business failure flags even when the HTTP/status code is 2xx.
- Live pending payout housekeeping now requeries queued payouts and applies terminal success/failure states when webhooks are delayed or missed.
- Transfer submit response parsing accepts either a scalar provider reference or an object payload; SwitchApp keeps `BankTransferResponseDto.Reference` as the immutable SwitchApp payout reference and stores provider references in `Id`/gateway transfer fields for later webhook matching and requery.

Staging env created locally at `.local/embedly-staging.env` with:
- `SWITCHAPP_EMBEDLY_STAGING_SOURCE_ACCOUNT_NUMBER=9710027601`
- `SWITCHAPP_EMBEDLY_STAGING_SOURCE_ACCOUNT_NAME=SwitchApp`
- Sterling/Embedly NGN currency ids are stored on the `SwAppPaymentGateways` row (`LiveModeApiCurrencyId` / `TestModeApiCurrencyId`) and injected through gateway resolution.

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
- Focused tests for provider wrapper success/failure mapping, transfer submit parsing, and payout status normalization
- Mapping documentation

## Mapping
- `GET /api/Payout/banks`: `bankCode`/`bankName` -> `ViewBankDetailDto.BankCode`/`BankName`.
- `POST /api/Payout/name-enquiry`: account name/number and destination bank code -> `ResolveBankAccountResponseDto`.
- `POST /api/Payout/inter-bank-transfer`: SwitchApp payout reference -> `customerTransactionReference`; provider `id`/`transactionReference`/`transactionRef` -> `BankTransferResponseDto.Id`; status is `queued` until requery/webhook reconciliation.
- `GET /api/Payout/status/{transactionRef}`: provider status maps to `success`, `failed`, `otp`, or `queued`; provider refs/session id/account details are carried onto `BankTransferResponseDto` for reconciliation.

## Dependencies
- WS1 and WS2 completion.

## Done Criteria
- Staging payouts complete end-to-end with correct persisted transfer states.

Current gap:
- Staging payout initiation/requery still needs an end-to-end run from the app with runtime credentials loaded.
- Payout webhook mutation is now requery-driven; webhook payload fields are used only to match the payout and select the provider requery reference.
