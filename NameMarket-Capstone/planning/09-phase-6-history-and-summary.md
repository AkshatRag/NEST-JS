# Phase 6: History and Summary

## Goal

Build the backend you've been waiting on at work: one merged activity feed with type lists, date ranges and totals, plus a summary endpoint with periods. You already have the contract and the test cases.

## What you'll learn

`UNION ALL` across tables, aggregates with `FILTER`, date math in UTC, query parameter parsing (lists, dates), validation that rejects instead of ignoring, keeping paging correct across merged sources.

## Endless reference

1. Notes: cluster 12 `13-the-history-api.md`, and the history findings in note 07 (no page maximum, no tie breaker, mixed wallet and user scoping).
2. Code: `src/components/marketplacev2/history/`.
3. Contract: Guru's Postman collection "MPV2 History, Summary, Date Range, Multi Type" (27 Oct 2026), and your frontend `src/helpers/history/historyApi.ts` and `src/types/history/index.ts`, which already speak this contract.

## Scope

Create the `transactions` table now (see [03-data-model.md](03-data-model.md)); its real rows arrive in phase 8, so tests insert sales directly.

1. **`GET /history`**: rows for the signed in user from listing events (listed, cancelled) and transactions (bought, sold), newest first.
   1. `type`: one value or a list (`type=BUY,SOLD` or repeated `type=BUY&type=SOLD`), case insensitive, duplicates allowed, unknown value is 400.
   2. `from`, `to`: `YYYY-MM-DD`, UTC, both inclusive (`to` means before the next midnight), impossible dates (2026-02-30) and `from > to` are 400.
   3. `search`, `sort` (`ASC`, `DESC`), `page`, `limit` (max 100, and a page maximum).
   4. Rows: `type, orderHash, domainName, tld, priceUsdt, feeUsdt, sellerUsdt, txHash, occurredAt`; missing values are `null`, never absent.
   5. `totals` per type for the same filters.
   6. Order by `occurred_at` then a tie breaker, so equal timestamps never swap between pages.
   7. Scope every bucket the same way (by user), then write down why Endless's mix of wallet and user scoping is a bug waiting to happen.
2. **`GET /history/summary?period=`** `all | 7d | 30d | 90d | this_month | this_year` (default `all`, unknown is 400): `{ period, spentUsdt, earnedUsdt, purchases, domainsSold, pendingCount }`. Amounts are integer strings in minor units; earned is after the fee. One SQL query with `SUM(...) FILTER (WHERE ...)`, not a loop.
3. Decide and document: is `7d` rolling (now minus 7 × 24h) or calendar days? Does `pendingCount` follow the period? These are the exact questions still open with Guru; answer them for your own API.

## Acceptance criteria

Turn every case in Guru's collection (A1 to A10, B1 to B5, C1 to C7) into an e2e test against your API, then add:

1. Paging through 250 rows with 50 identical timestamps returns each row once.
2. A user never sees another user's rows, whatever filters they send.
3. Summary figures equal the sum of the matching history rows (a property test over random data).

## Tests to write

Unit: list parsing, date parsing and `to` inclusivity, period boundaries (including the first second of a month in UTC when it is still the previous month in India). e2e: the collection cases and the three above.

## Compare with Endless

When Guru's version is deployed, read his code next to yours. Answer the four open questions from his code (units, fee, pending, 7d). Then read your own frontend fallback (`historyApiHasRanges`) and decide what you'd change now that you've built the server side.

## Frontend

Point a copy of your work History page at your API. If the contract matches, it should mostly just work; anywhere it doesn't is a lesson about contracts.
