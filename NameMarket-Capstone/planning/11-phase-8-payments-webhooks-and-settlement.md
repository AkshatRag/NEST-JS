# Phase 8: Payments, Webhooks and Settlement

## Goal

A buyer pays by card (Stripe test mode). The sale completes only when the name really reaches the buyer's wallet, and the system copes with every way that can go wrong: duplicate webhooks, late transfers, sellers who never transfer.

## What you'll learn

Stripe Checkout, webhook signature verification on the raw body, idempotent event processing, combining two outside signals (a payment and a chain event) into one state machine, timeouts handled by scheduled jobs, money math.

## Endless reference

1. Notes: cluster 09 `01-webhook-receivers-overview.md`, `02-signature-verification-deep-dive.md`, `04-payment-webhook-to-order-handoff.md`; cluster 11 (Stripe, Coingate, Cryptomus); cluster 03 `04-payment-reconciliation-and-transaction-cron.md`.
2. Code: `src/components/payment-management/`, the Stripe integration, and the v1 marketplace's pending row plus cron confirmation.

## Scope

1. **`POST /orders/:hash/checkout`** (signed in, verified wallet, not the seller): creates a Stripe Checkout Session for the order price, with `order_hash` and `buyer_user_id` in metadata, and returns its URL. The order stays `active` until payment is confirmed.
2. **`POST /webhooks/stripe`**: raw body (configure Nest to keep it for this route only), verify with `stripe.webhooks.constructEvent`, insert into `webhook_events` with `ON CONFLICT DO NOTHING`, and only process events that were actually new.
3. **On `checkout.session.completed`**: transition the order `active → paid`, set the buyer, write a `paid` event, email the seller "transfer this name to 0x… within 48 hours". If the order is no longer active (cancelled or bought in the meantime), mark it for refund instead of selling it twice.
4. **Completion** (from phase 7's poller): a `Transfer` of a `paid` order's token to the buyer's wallet transitions it to `filled` and inserts a `transactions` row with `computeSplit` amounts and the transfer tx hash, in the same transaction.
5. **Timeout.** A scheduled job turns `paid` orders older than 48 hours into `refund_due` and notifies an admin. `POST /admin/orders/:hash/refunded` (calling Stripe's refund API in test mode) moves it to `refunded`.
6. **Transfers to the wrong place.** A `paid` name transferred to someone other than the buyer becomes `refund_due` too.

## Acceptance criteria

1. Replaying the same webhook (Stripe CLI `stripe events resend`) changes nothing the second time.
2. A webhook with a bad signature returns 400 and changes nothing.
3. Paying for an order that was just cancelled leads to `refund_due`, never `filled`.
4. The full happy path works end to end: pay with card 4242…, transfer in MetaMask, see `filled`, a transaction, and both sides in History with the right amounts.
5. Transaction amounts always satisfy `fee + seller = price`.

## Tests to write

1. Unit: every new `transition` pair, the 48 hour rule with a fake clock, the amounts.
2. e2e: signed and unsigned webhooks (sign test payloads with your webhook secret), replay, the cancelled while paying race, the timeout.

## Compare with Endless

Cluster 09 rates how well each Endless webhook verifies its sender. Use its checklist on yours. Then compare your "payment plus chain event" settlement with Endless v2, where the buyer pays on chain through Seaport and payment and transfer happen in one transaction. Write down why Seaport removes this whole phase's problem, and what that tells you about why marketplace v2 exists.
