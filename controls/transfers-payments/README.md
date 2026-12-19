# Transfers and payments

A customer who taps Send again after a lost connection should be able to learn what happened without paying twice.

**Use this module** for money movement with repeatable requests or workers.

Idempotency means that retrying one instruction produces one financial outcome. Reconciliation means comparing independent records to establish what actually settled.

Start with [TRF-001 · Prevent duplicate transfer execution](TRF-001.md).

Walk through [a payment with a missing provider reply](../../guides/payment-timeout.md) from the customer inquiry to the final balance.

Follow the money flow into [AZ-001](../authorization/AZ-001.md), [LED-001](../wallets-ledgers/LED-001.md), [WH-001](../webhooks-integrations/WH-001.md).
