# Phase 4: Domains, Browsing and Pagination

## Goal

Real names from a real (test) contract, a browse API with filters and sorts, offset pagination then cursor pagination, and a watchlist.

## What you'll learn

Deploying and reading an ERC721 contract, query builders, indexes and `EXPLAIN`, offset versus cursor pagination, stable sorting, many to many with data.

## Endless reference

1. Notes: cluster 12 `06-browsing-orders-filters-and-cursor-pagination.md`, `07-watchlist-listing-status-history-and-transactions.md`; cluster 05 `01-blockchain-fundamentals-primer.md`, `02-web3js-and-ethersjs-two-libraries-one-job.md`.
2. Code: `src/components/marketplacev2/order/util/order-cursor.util.ts`, `order.service.ts` (browse, my domains), `watchlist.service.ts`.

## Scope

1. **The contract.** Deploy an OpenZeppelin ERC721 on Polygon Amoy with Remix (or Foundry if you're curious), with an owner only `mint(to, tokenId, name)`. Mint 30 names to two of your test wallets. Get test POL from a faucet. Put the address in config.
2. **Seed script.** `npm run seed:domains` reads `tokenURI` or your stored names and owners from chain with ethers and upserts `domains`. Running it twice changes nothing (upsert on `(contract_address, token_id)`).
3. **`GET /domains`** (offset): `page`, `limit` (max 100), `tld`, `q` (name contains, escaped for `LIKE`), `sort` (`newest`, `name`). Returns `{ data, page, total, hasNext }`.
4. **`GET /listings/feed`** (cursor): the browse feed of listed names (empty until phase 5; seed a few fake orders in a test). Sorts `newest`, `price_asc`, `price_desc`. The cursor encodes the sort value and the id; reject a cursor made for a different sort with 400 `CURSOR_MISMATCH` (Endless note 06 found this missing).
5. **`GET /domains/:tld/:name`**: one name with owner and (later) its active listing.
6. **`GET /me/domains`**: names owned by my verified wallet.
7. **Watchlist**: `POST /watchlist/:domainId` (idempotent), `DELETE /watchlist/:domainId`, `GET /watchlist`.
8. Indexes for every filter and sort you offer. Run `EXPLAIN ANALYZE` on the feed query with 10,000 fake rows and confirm it uses them.

## Acceptance criteria

1. Paging through the whole feed returns every row exactly once, even when many rows share the same price or created time.
2. Adding the same name to the watchlist twice leaves one row and returns 200 both times.
3. `q=%` doesn't match everything (wildcards escaped).
4. The feed query plan shows an index scan, not a sequential scan, at 10,000 rows.

## Tests to write

1. Unit: cursor encode and decode, mismatch rejection, `LIKE` escaping.
2. e2e: the "every row exactly once" test with 250 rows and many equal prices, for each sort; watchlist idempotency.

## Compare with Endless

Endless uses offset pagination almost everywhere and cursor pagination only in marketplace v2. Write when you'd pick each, and why your History page at work (offset, "Show N more") is fine with offsets but an infinite feed isn't.

## Frontend

Browse page with filters and an infinite scroll driven by the cursor, name page, heart button for the watchlist with an optimistic update.
