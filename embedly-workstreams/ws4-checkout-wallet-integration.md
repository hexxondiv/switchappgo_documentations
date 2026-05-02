# WS4: Checkout Wallet Integration

## Status
Implemented as the Sterling/Embedly temporary checkout wallet adapter. Final webhook-driven reconciliation remains in WS5; WS4 includes requery fallback through the existing virtual-account status-check job.

## Goal
Integrate Embedly temporary checkout wallets into SwitchApp checkout flow.

## Scope
- Create/list checkout wallets and fetch wallet transactions.
- Organization prefix mapping support if required by merchant setup.
- 30-minute expiry-aware workflow.

## Tasks
1. Implement checkout wallet create/list/query methods.
2. Map checkout wallet references to SwitchApp transaction references.
3. Add expiry handling and regeneration behavior.
4. Add fallback polling/requery for delayed webhook scenarios.

## Deliverables
- Checkout wallet adapter in gateway service
- Checkout transaction mapping notes
- Staging verification scenarios

## Implementation Notes
- SwitchApp entry point: `EmbedlyPaymentGatewayService.InitializeReservedVirtualAccountTransactionAsync`.
- Provider create endpoint: `POST /api/v1/checkout-wallet`.
- Provider list endpoint: `GET /api/v1/checkout-wallet`.
- Provider transaction requery endpoint: `GET /api/v1/checkout-wallet/{walletId}/transactions`.
- Provider prefix endpoint: `GET /api/v1/prefix-map`.
- The provider wallet number is returned to checkout as a `GatewayReservedVirtualAccounts` bank-transfer option.
- `invoiceReference` is the immutable SwitchApp `SwAppTxRef`.
- `expectedAmount` is the SwitchApp charged amount in NGN major units, following WS1 until staging proves otherwise.
- `organizationId` is read from the gateway public-key slot, populated by `SWITCHAPP_EMBEDLY_STAGING_ORGANIZATION_ID` in non-production seeds.
- `organizationPrefixMappingId` is read from the gateway encryption-key slot, populated by `SWITCHAPP_EMBEDLY_STAGING_PREFIX_MAPPING_ID` in non-production seeds.

## Stored Transaction Mapping
| SwitchApp field | Sterling/Embedly value |
| --- | --- |
| `GatewayCode` | `embedly` |
| `Internal_GatewayTxId` | checkout wallet `id` |
| `Internal_GatewayTxRef` | checkout `checkoutRef`, later transaction `reference`/`sessionId` after requery |
| `ReservedVirtualAccountGatewayCode` | `embedly` |
| `ReservedVirtualAccountBankCode` | `232` |
| `ReservedVirtualAccountNumber` | checkout wallet `walletNumber` |
| `VirtualAccountReservedAt` | wallet `createdAt` |
| `VirtualAccountDeallocationScheduleDate` | wallet `expiresAt`, fallback `created + 30 minutes` |

## Expiry and Requery Behavior
- If a transaction already has a non-expired Embedly checkout wallet, checkout returns the stored wallet details instead of creating another wallet.
- If the stored wallet is expired or missing, a new checkout wallet is created for the same current `SwAppTxRef`.
- A delayed webhook fallback is scheduled through `ScheduleVirtualAccountTransactionStatusCheck`.
- Requery marks the transaction successful when a `Completed` wallet transaction exists with amount greater than or equal to the SwitchApp charged amount.

## Staging Verification Scenarios
1. Create a checkout wallet for an NGN transaction and confirm checkout displays Sterling Bank account `232`.
2. Reinitialize the same unpaid checkout before expiry and confirm no duplicate wallet is created.
3. Simulate or perform payment, then run the scheduled requery and confirm transaction moves to successful/pending-completion according to transaction type.
4. Reinitialize after expiry and confirm a fresh wallet is created.
5. Confirm missing `SWITCHAPP_EMBEDLY_STAGING_ORGANIZATION_ID` or `SWITCHAPP_EMBEDLY_STAGING_PREFIX_MAPPING_ID` fails fast with a configuration error.

## Dependencies
- WS1 and WS2 completion.

## Done Criteria
- Checkout payment collection works in staging with accurate reconciliation.
