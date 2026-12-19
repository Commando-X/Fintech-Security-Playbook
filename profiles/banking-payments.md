# Digital banking and payment processing

Trace one journey from the person giving the instruction to the record that proves where the money ended up. A wallet provider may own every step. A processor may delegate identity checks or balances to a partner. Record who enforces each applicable requirement and what evidence your team can obtain.

| Feature present in this flow | Start with | Evidence to request |
| --- | --- | --- |
| Merchant starts collecting payments or requesting payouts | [MER-001](../controls/merchants/MER-001.md) | Business verification decision tied to the requested capability |
| Merchant connects a server using a secret API key | [MER-002](../controls/merchants/MER-002.md) | Merchant, environment and action limits plus revocation evidence |
| Customer changes a payout account | [ATH-001](../controls/authentication/ATH-001.md) | Fresh approval tied to the destination |
| Account access can be recovered | [ATH-002](../controls/authentication/ATH-002.md) | Recovery decision, expired sessions and separate payout approval |
| Customer views records or downloads a statement | [AZ-002](../controls/authorization/AZ-002.md) | Owner and delegate results, including exports after revocation |
| Staff can invite teammates or change roles | [AZ-003](../controls/authorization/AZ-003.md) | Allowed grants, denied self-promotion and effective revocation |
| Customer initiates a transfer or payout | [TRF-002](../controls/transfers-payments/TRF-002.md) | Exact amount, fee-inclusive funds and limit checks before dispatch |
| Customer pays in a different currency | [FX-001](../controls/currency-conversion/FX-001.md) | Accepted quote, both ledger amounts and provider units |
| Customer or delegate instructs a debit | [AZ-001](../controls/authorization/AZ-001.md) | Account and action permission decision |
| Payout eligibility depends on identity checks | [KYC-001](../controls/kyc-onboarding/KYC-001.md) | Verified decision and current tier policy |
| Service posts both sides of an internal transfer | [LED-001](../controls/wallets-ledgers/LED-001.md) | Matching entries that commit together |
| Client or worker can retry a payment | [TRF-001](../controls/transfers-payments/TRF-001.md) | One settlement across retries |
| Provider pushes payment status | [WH-001](../controls/webhooks-integrations/WH-001.md) | Verified, matching event and resulting posting |

For a worked example across payment, wallet and support teams, follow [Ada’s payment after a timeout](../guides/payment-timeout.md).

For a processor that never holds a balance, establish which partner is authoritative for settlement. If you cannot see how it handles retries, record the dependency and request evidence. For another product type, browse the [feature index](../README.md) and add product-specific risks to your worksheet.
