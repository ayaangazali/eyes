---
task: Credit settled delayed Stripe top-ups from issue #128
files:
  - packages/payments/src/index.ts
  - packages/payments/src/index.test.ts
---

## Why

Stripe can send an unpaid Checkout completion for a delayed payment and send a separate event when the payment settles. Eyes must credit the balance when the paid event arrives. Both success events use the same Checkout Session ID as the ledger reference so retries and overlapping deliveries can reuse the existing deduplication.

## Verification

The payments unit suite checks signed Checkout events for pending, settled, and failed payments and verifies that both paid events produce the same top-up reference.
