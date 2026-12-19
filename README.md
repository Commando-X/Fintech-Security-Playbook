# Fintech Security Playbook

**If a customer taps Send twice, how many times do they pay?** Follow [Ada’s ₦2,500 payment](guides/payment-timeout.md) to see what she sees after a lost reply, who checks whether her supplier was paid and when she can spend the money again.

This playbook helps people who build financial products agree on how money should move, what could go wrong and what evidence would give them confidence to ship. You can read it here without installing anything.

## Try it with one feature

1. **Pick a money flow.** Open the [banking and payments profile](profiles/banking-payments.md). Choose the steps your customer actually takes, such as adding a payout account or sending money.
2. **Read one control together.** A control is a promise your product needs to keep. Start with its short story, then ask the engineer who owns the feature to show how the product behaves in the acceptance checks.
3. **Write down what you know.** Copy the [launch worksheet](guides/launch-readiness.md). Give each open question an owner and a next step. An untested promise stays open.

## Find your question

| When your product lets someone… | Ask your team… |
| --- | --- |
| Change a payout destination | [How do we confirm who is making the change?](controls/authentication/README.md) |
| Recover access after losing a phone | [Can support restore access without redirecting payouts?](controls/authentication/ATH-002.md) |
| Onboard a business or connect its software | [Who can approve the merchant, and what can its API key do?](controls/merchants/README.md) |
| Look up a customer or download a statement | [Can one customer see another’s private details?](controls/authorization/AZ-002.md) |
| Invite staff or change a role | [Can someone give themselves more privileges?](controls/authorization/AZ-003.md) |
| Enter a transfer amount | [What happens with a negative amount or a payment larger than the available balance after fees?](controls/transfers-payments/TRF-002.md) |
| Send money in another currency | [Can the payout exceed the conversion the customer approved?](controls/currency-conversion/FX-001.md) |
| Spend from a shared account | [Who has permission to move this money?](controls/authorization/README.md) |
| Start payouts after an identity check | [What counts as a verified customer?](controls/kyc-onboarding/README.md) |
| Send money between wallets | [Can one wallet lose money without the other receiving it?](controls/wallets-ledgers/README.md) |
| Retry a payment | [Can one instruction settle twice?](controls/transfers-payments/README.md) |
| Receive a payment update | [Does this confirmation belong to this payment?](controls/webhooks-integrations/README.md) |

**Choosing a priority.** Essential means an applicable feature depends on this protection. Recommended means the protection is a sound default whose omission deserves an explanation. Context-dependent means the product design or exposure determines whether it is needed. An exception needs an owner and a review date.

## Choose a guide

- [Founders and product teams](guides/for-founders.md) can turn a customer story into launch questions.
- [Engineers and QA](guides/for-engineers.md) can turn a requirement into a test and collect evidence.
- [Coding agents](AGENTS.md) can select controls, trace local code and write an evidence-based review. The [sample review](examples/review.md) shows how to report gaps.

## Where the draft stands

Thirteen draft controls are ready to try. Each awaits peer review. The [draft review and roadmap](ROADMAP.md) tracks remaining coverage, including cards, lending and Web3, and the decisions needed before publication. Fraud operations, jurisdiction-specific legal obligations and independent assessments need their own owners alongside this work.

To improve a control, start with the [contribution guide](CONTRIBUTING.md).
