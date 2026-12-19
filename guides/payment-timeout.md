# Ada’s ₦2,500 payment lost its reply. Did the supplier get paid?

Ada has ₦4,000 in her wallet. She approves one fee-free ₦2,500 payment to a supplier at another bank. The provider receives the instruction, but the connection closes before it replies. Ada opens the app again. What should she see, and who can decide what happens to her money?

For this walkthrough, the wallet reserves funds before dispatch. A **hold** sets money aside. **Posted balance** is the amount on the books. **Available balance** is what Ada can still spend. Use the balance model and provider agreement for your own product when adapting this example.

| Moment | What Ada sees | Who acts and what they check |
| --- | --- | --- |
| Ada confirms | Supplier, ₦2,500, fee ₦0 | The payment service checks her authority over the source wallet and records the approved details under one transfer reference. [Account permission](../controls/authorization/AZ-001.md) |
| Funds are reserved | Processing · ₦1,500 available | The wallet reserves ₦2,500 once. The posted balance is still ₦4,000. The worker can dispatch only against the durable instruction and hold. |
| The provider reply is lost | Processing · same reference and balance when Ada retries | The payment service records the uncertain outcome. A repeated instruction retrieves the transfer. The worker retains the original provider reference. [Retry handling](../controls/transfers-payments/TRF-001.md) |
| Ada contacts support | “We’re checking your ₦2,500 payment. Please keep this reference. We’ll update you by the time shown here.” | Support looks up the transfer and gives the next update time set by payments operations. It can open a case. It has no authority to send another payment or release the hold. |
| The case comes due | A status update even if the investigation is still open | The assigned payments operator checks the provider’s authoritative status or settlement report. Match the provider account, reference, beneficiary, amount and currency. Escalate missing or conflicting evidence to the settlement owner at the product’s documented deadline. [Provider confirmations](../controls/webhooks-integrations/WH-001.md) |

## How the case closes

| Evidence for the original instruction | Customer outcome | Authorized ledger action |
| --- | --- | --- |
| Matched evidence confirms final settlement | Paid · ₦1,500 available | The settlement service consumes the hold and posts the debit once, together with its balancing entry. Posted balance becomes ₦1,500. |
| Matched evidence confirms a final failure with no settlement, and the worker can no longer dispatch this instruction | Failed · ₦4,000 available | The settlement service closes the instruction and releases the hold once. Posted balance remains ₦4,000. Ada can authorize a new payment. |
| Only a timeout, a missing record, or conflicting updates | Still checking · ₦1,500 available | Keep the case open with an owner, escalation time and next customer update. Investigate under the product’s hold-resolution policy. |

The operator records the evidence reference and decision. Only the authorized settlement process changes the balance. Repeated, late or simultaneous updates must leave one final outcome. Route a conflict after closure to an exception case and preserve the original postings.

## Try it together before launch

Use a fictional wallet and a local provider double. Have it record a settlement and drop the reply. Retry Ada’s instruction, restart the worker and deliver the same confirmation twice. Inspect the provider’s count of settled payments, the wallet postings and the customer-visible state. Expect one settlement, one ₦2,500 debit, zero remaining hold and ₦1,500 available. In a fresh run, confirm a final failure and expect zero debits, zero hold and ₦4,000 available. In a third run, supply no conclusive evidence and verify the case reaches its owner while Ada receives an update.

The founder can explain what Ada hears. Support can locate the owner and deadline. An engineer or agent can attach the observed balances, reference and executed checks to the [launch worksheet](launch-readiness.md). This is an illustrative exercise. Your provider defines which evidence counts as final. For an example of provider-specific timeout and retry semantics, see [Adyen’s API idempotency guide](https://docs.adyen.com/development-resources/api-idempotency/).
