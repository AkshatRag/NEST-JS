# Phase 5: Listings as Signed Orders

## Goal

A seller lists a name by signing typed data in their wallet. The backend proves the order is genuine and allowed, stores it, serves it, and ends it on cancel or expiry. This is the heart of marketplace v2, in a size you can hold in your head.

## What you'll learn

EIP712 typed data, hashing and recovering typed signatures, on chain reads (`ownerOf`, `isApprovedForAll`), database state machines, partial unique indexes, scheduled jobs.

## Endless reference

1. Notes: cluster 12 `03-seaport-primer-and-the-order-entity.md`, `04-creating-and-validating-an-order.md`, `05-cancel-expiry-and-the-listing-expiry-scheduler.md`.
2. Code: `src/components/marketplacev2/order/order.service.ts` (create, cancel), `listing-expiry.scheduler.ts`; frontend `src/lib/seaport-order-builder-v5.ts` (`computeSplit`, `EIP712_TYPES`).

## Scope

1. **Order type.** Your own small EIP712 type, not Seaport:
   ```
   Order { address seller; address token; uint256 tokenId; uint256 priceUsdt; uint16 feeBps; uint64 startTime; uint64 endTime; bytes32 salt }
   ```
   Domain: name `NameMarket`, version `1`, chainId 80002 (Amoy), verifyingContract your ERC721 (or a placeholder address in config).
2. **A shared builder.** One small TypeScript file (types, domain, `hashOrder`, `computeSplit`) used by both the API and the frontend, copied or as a local package, so both always compute the same hash. Endless does this with `@endlessdomains/order-builder`.
3. **`POST /orders`** `{ order, signature }` behind `VerifiedWalletGuard`. Check in this order and return a stable code for each failure:
   1. Shape and ranges (DTO): price > 0 and ≤ a max, fee is 250, end after start, duration 7, 30 or 90 days.
   2. `seller` equals the token's wallet claim (`NOT_YOUR_WALLET`).
   3. Signature recovers to `seller` (`BAD_SIGNATURE`).
   4. On chain: `ownerOf(tokenId) == seller` (`NOT_OWNER`) and `isApprovedForAll(seller, operator)` (`NOT_APPROVED`). Retry a failed RPC once, then 503 `CHAIN_UNAVAILABLE`.
   5. Insert. The partial unique index rejects a second active order for the name (`ALREADY_LISTED`).
   6. Write a `listed` listing event in the same transaction.
4. **`POST /orders/:hash/cancel`**: seller only, active only, writes `cancelled`.
5. **One `transition(order, to)` function** owning every status change and refusing illegal ones (filled can't become active). Every status change in later phases goes through it.
6. **Expiry sweep** with `@nestjs/schedule` every minute: `UPDATE orders SET status='expired' WHERE status='active' AND end_time < now() RETURNING id`, then events for the returned rows.
7. **Serving rule.** Public endpoints only ever return orders that are active and inside their time window, even if the sweep hasn't run yet. Endless calls this the "servable order" rule (note 05).
8. **`GET /me/listings`**.

## Acceptance criteria

1. Changing one field of a signed order (price) makes it fail with `BAD_SIGNATURE`.
2. A wallet that doesn't own the token gets `NOT_OWNER`, and one that hasn't approved gets `NOT_APPROVED`.
3. Two simultaneous listings of the same name produce exactly one active order.
4. An order past its end time disappears from the feed immediately, and becomes `expired` within a minute.
5. The frontend and backend compute the same hash for the same order (a shared test vector).

## Tests to write

1. Unit: typed data hash against a fixed test vector, `computeSplit` (price 8,460 USDT gives fee 211.50 and seller 8,248.50, in minor units), every `transition` pair.
2. e2e with a mocked chain reader: every rejection code, the race, cancel rules, the sweep.

## Compare with Endless

Read the twelve local checks in note 04. Which did you skip, and does it matter at your scale? Note the caveat in note 05: a cancelled order's signature still exists until it expires. Write one paragraph on why that is acceptable for Seaport and what it would mean for a real settlement contract.

## Frontend

The list flow: approval check, `signTypedData` with wagmi, post, show errors by code. The cancel button. You've built this exact flow at work, now you see the other side.

## Stretch

Real Seaport 1.6 on Amoy: build Seaport orders instead of your own type and fill one with a second wallet. Only after the whole project is done.
