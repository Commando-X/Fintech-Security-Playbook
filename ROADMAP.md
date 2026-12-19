# Draft review and release work

The playbook has thirteen draft controls across eight modules, including [Merchants](controls/merchants/README.md). The [banking and payments profile](profiles/banking-payments.md) maps financial features to their first review questions.

| Draft issue | Decision for this edition | Evidence needed to close it |
| --- | --- | --- |
| A module can have several controls and still leave important customer journeys uncovered. | Track remaining behaviors below. Split controls where owners or tests differ. | A reviewer maps each Phase 1 topic below to reviewed, testable requirements or an explicitly deferred item. |
| A missing provider integration in a checkout could be mistaken for a failed control. | Use five distinct statuses and a sample report tied to local files. | Two different agents independently review the fixture and a human checks their evidence and limitations. |
| Founders need to explain what a control protects before using it in a launch decision. | Start with a customer question and a filled worksheet row. | A founder picks a relevant control, explains its consequence and identifies the next decision without coaching. |
| Release and private disclosure responsibilities still need named owners. | Keep controls in draft pending peer review. | Maintainers confirm the license, private reporting channel, reviewers, review dates and a release tag. |

## Phase 1 coverage still to write or expand

| Module | Remaining work |
| --- | --- |
| Authentication | Login, MFA policy, session lifecycle beyond payout-account recovery, device and credential changes, service identities |
| Authorization | Broader transaction approval, emergency access and access recertification |
| KYC and onboarding | Duplicate identity decisions, manual review workflow, full tier and limits matrix |
| Wallets and ledgers | Holds and releases, pending balances, fee and rounding rules, reconciliation and audit history |
| Transfers and payments | Fee disclosure across payment types, recipient confirmation and full transaction lifecycle |
| Webhooks and integrations | Provider-specific contract reviews, freshness windows, retry exhaustion and reconciliation ownership |

Next, peer-review the transfer and ledger controls together. Use the [payment timeout walkthrough](guides/payment-timeout.md) to check authorization, the hold, provider evidence, escalation and settlement with a founder and payments operator. Record unclear requirements as edits and retain test evidence separately from customer data.

Merchant coverage starts with business verification and secret API keys. Follow-up topics include staff invitations and offboarding, settlement-account ownership changes, and disputes and refunds.

Quoted currency conversion now has a first control. Variable-rate execution, treasury exposure and reconciliation operations need further coverage.

Later phases cover additional products, regional guidance with qualified reviewers, and optional integrations after compatibility testing.
