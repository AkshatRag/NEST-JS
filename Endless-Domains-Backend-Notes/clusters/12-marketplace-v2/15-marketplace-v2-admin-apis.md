# 15. Marketplace V2 Admin APIs

## What this is

Marketplace v2 shipped its tables in September, but the admin panel had no way to look at them except the `admin-token` protected `_health` routes. Between 6 and 22 October 2026 a whole new admin module arrived, `src/components/admin/marketplacev2-management`, the second sub folder ever to live under `src/components/admin` (the first is `user-management`, see [cluster 07](../07-admin-cms-and-marketing/01-admin-user-management.md)). The commits, in order, are `fd04bbcc` (6 Oct, the first list and detail APIs plus email lookup), `6b92a1fe` (15 Oct, the poller admin controller), `2f51f97b` (16 Oct, `SuperAdminOnlyGuard`), `e04edd3c` (22 Oct, stats and filters for charts) and `468bd237` (22 Oct, the marketing "Insights" audience, owner scope and data health). It is wired in `app.module.ts` as `Marketplacev2ManagementModule`, imported right after `UserManagementModule`.

Everything here sits under the global prefix, so the real paths start `/api/v1/admin/marketplacev2`. Every response uses the normal `{ success, statusCode, message, result }` envelope through the shared `Response` class, unlike the public `/market` routes from note 11.

## How the module is put together

`Marketplacev2ManagementModule` registers the v2 entities (orders, listing status, listing history, watchlist, transactions, poller anomalies) plus `User` and `WalletAddressEntity` with its own `TypeOrmModule.forFeature`, which the comment notes is fine to do twice in Nest. That way the admin service reads the tables directly and "nothing under src/components/marketplacev2 needs to change". The two exceptions are live state that exists only inside running services: it imports `PollerModule` for the `'ChainEventSource'` token and `PollerAnomalyService`, and `MarketDataModule` (which now exports `MarketDataHealthService` for this purpose).

There are two controllers. `Marketplacev2ManagementController` is read only on purpose: its comment says no POST, PUT or DELETE belongs there, and it has no class level guard, so each handler names its own guards and a new route cannot inherit the wrong access by accident. `PollerAdminController` is the write side, at `/admin/marketplacev2/poller`, with a class level guard pair.

The service is `Marketplacev2ManagementService` (about 1,200 lines), registered under the string token `Marketplacev2ManagementServiceInterface`, plus a helper `AdminUserLookupService`.

## The three guards

All three are thin subclasses of the older `SuperAdminAccessGuard` (`src/@core/common/guards/super-admin-token.guard.ts`). That guard re reads the `Authorization` header, calls `jwt.verify` with `JWT_ACCESS_TOKEN_SECRET`, overwrites `request.user` with the decoded payload, and lets the role through. Admin tokens come from the RBAC login (`rbac-user-repo.ts`, `generateJwt`), whose payload is `{ userId, role, email }`, so `role` and `email` are available to the handlers. On 16 October the role check was moved into a `protected isAllowedRole(role)` method (still `superAdmin` or `Admin`) precisely so subclasses can narrow or widen it.

| Guard | File | Roles admitted | Extra behaviour |
|---|---|---|---|
| `SuperAdminAccessGuard` | `super-admin-token.guard.ts` | `superAdmin`, `Admin` | none |
| `SuperAdminOnlyGuard` (new, `2f51f97b`) | `super-admin-only.guard.ts` | `superAdmin` only | used on the cursor rewind, and also on a domain resync route in `domain-detail.controller.ts` line 80 |
| `MarketplaceInsightsGuard` (new, `468bd237`) | `marketplace-insights.guard.ts` | `superAdmin`, `Admin`, `marketing` | sets `request.audience` to `insights` for `marketing`, `operations` for the others |

The role strings come from `AdminRole` in `src/@core/common/enum/admin-role.enum.ts`. Every route also puts `AccessTokenGuard` first. Each new guard has a spec (8 and 6 tests).

## Two audiences, and owner scope

Two ideas run through every route, and you need both to read the endpoint table.

The audience. `operations` (superAdmin and Admin) sees everything. `insights` (the marketing role) is meant to see no identities: no emails, wallets, user ids, order or transaction hashes. `audience.ts` implements this with two helpers. `assertInsightsFilters` returns 400 if an Insights caller filters by `buyer`, `seller`, `maker`, `userId`, `userEmail`, `orderHash`, or `tokenContract` together with `tokenId`. `maskIdentities` walks the response and drops any key in `INSIGHTS_HIDDEN_FIELDS` (`userId`, `userEmail`, `maker`, `makerEmail`, `buyer`, `buyerEmail`, `seller`, `sellerEmail`, `filledBy`, `txHash`, `fillTxHash`, `orderHash`, `counter`, `salt`, `conduitKey`) at any depth. For Insights, the list methods also skip the email lookups entirely. Please read the bug section below, because the masking does not actually work on the list routes.

Owner scope. Most list and stats queries accept `owner`, validated by `OWNER_SCOPE_PATTERN` in `owner-scope.ts`: `all` (the default), `mine` (the signed in super admin's own data, found by matching their admin email against `tbl_user`), `marketing` (every `tbl_user` whose email has a live `marketing` row in `tbl_role-base-user`), or a single user uuid. Only `superAdmin` may pass anything other than `all`; anyone else gets 403 "Viewing another user is limited to super admins".

## Every endpoint

All paths below are relative to `/api/v1/admin/marketplacev2`. "Ops" means `AccessTokenGuard` plus `SuperAdminAccessGuard`. "Insights" means `AccessTokenGuard` plus `MarketplaceInsightsGuard`.

| Method and path | Guard | Returns |
|---|---|---|
| `GET /orders` | Ops | Paginated orders (every column except the signed payload), plus `makerEmail` and `buyerEmail`. Filters: `owner`, `status`, `invalidReason`, `maker`, `buyer` (matched on `filledBy`), `domainName` (ILIKE), `tld`, `tokenId`, `createdAfter/Before`, `minPriceUsdt/maxPriceUsdt` (decimal USDT), `userEmail`, `sortBy` (`createdAt`, `priceUsdt`, `status`, `filledAt`), `sortOrder`. |
| `GET /orders/:orderHash` | Ops | One full order with emails. 404 if missing. |
| `GET /listing-status` | Ops | Paginated `tbl_marketplacev2_listing_status` with `userEmail`. Filters: `owner`, `status`, `domainName`, `userId`, `userEmail`, `updatedAfter/Before`, sort by `updatedAt` or `domainName`. |
| `GET /owners?q=` | Ops, and the service also requires `superAdmin` | Up to 50 users with marketplace orders, `{ userId, email, orders }`, for the owner picker. |
| `GET /listing-summary/:orderHash` | Ops | One listing's life: status, price, `createdAt`, `filledAt`, `timeToSaleSeconds`, a count per event type, and every history event with its `txHash`. |
| `GET /transactions/:orderHash` | Ops | One sale record with `buyerEmail` and `sellerEmail`. |
| `GET /system/poller` | Ops | Exactly the `PollerStatus` that `GET /marketplacev2/poller/health` returns, but behind JWT guards instead of the static admin token. |
| `GET /system/market-data` | Ops | `MarketDataHealthService.getHealth()`. 200 with `enabled: false` is a normal answer when market data is off. |
| `GET /watchlist` | Insights | Paginated watchlist rows, each with the `domainName` of the token's newest order (or null), plus `userEmail` for Ops. Filters: `owner`, `userId`, `tokenContract`, `userEmail`, `createdAfter/Before`. |
| `GET /listing-history` | Insights | Paginated history events sorted by `occurredAt` (never `createdAt`). Filters: `owner`, `eventType`, `userId`, `domainName`, `tokenContract`, `orderHash`, `occurredAfter/Before`, `userEmail`. |
| `GET /transactions` | Insights | Paginated sale records. Filters: `owner`, `transactionType`, `buyer`, `seller`, `domainName`, price range, `orderHash`, `tokenId`, `occurredAfter/Before`, `userEmail` (matches buyer or seller wallet). |
| `GET /stats/summary` | Insights | KPI block: active listings and their total value, invalid count by reason, expired count, sales count, volume, fees and seller receives in the window, watcher total, open anomalies. `compare=previous` adds the equal length window just before. |
| `GET /stats/sales` | Insights | Sales per `day` or `week` (Monday start, UTC). `fill=true` returns every bucket with zeros and a `partial` flag. |
| `GET /stats/order-status` | Ops | Every order status and invalid reason with counts, all time, or by `createdAt` when both `from` and `to` are sent (one alone is 400). |
| `GET /stats/time-to-sale` | Insights | Filled orders in four buckets: `<1h`, `1-24h`, `1-7d`, `>7d`. |
| `GET /stats/anomalies` | Ops | Open anomalies per kind and a 14 day daily series, optionally zero filled. |
| `GET /stats/listing-events` | Insights | History events per day per event type. |
| `GET /stats/listing-integrity` | Ops | Per event type: events, orders, orders with repeated events, orphan events (no matching order row), a crosstab of event type against current order status, and up to 20 example orders with repeats and their tx hashes. |
| `GET /stats/participants` | Insights | Unique buyers and sellers in the window, split first time against returning, plus per bucket counts. Counts only. |
| `GET /stats/health` | Ops | Reconciliation checks, see below. |
| `GET /stats/top-watched` | Insights | Most watched tokens, default 10, max 25, with domain names. |

Shared rules from the DTOs: pages default to 10 rows and a `limit` above 100 is a 400, not a silent clamp. Prices are decimal strings matching `DECIMAL_USDT_PATTERN` (up to 6 places), converted to minor units with `BigInt` in `usdt-amount.ts`, never a JavaScript number. Token ids are digit strings up to 80 digits. Every stats window defaults to the last 30 days, cannot exceed 366 days, and `from` after `to` is a 400. Every sort column comes from a fixed map, never straight from the query string. Lists use the app's usual offset pagination (`paginateResponse`), not the cursor pagination of the public v2 routes.

## Emails instead of raw ids

The v2 tables store user ids and wallet addresses, which an admin cannot read. `AdminUserLookupService` turns a whole page of ids into emails with one query per page, never one per row (`emailsByUserId`, `emailsByWallet`), and drops anything that is not a uuid before it reaches the database so a bad value cannot cause a cast error. `user-email-search.ts` goes the other way for the `userEmail` filters: two subqueries (`USER_IDS_BY_EMAIL`, `WALLETS_BY_EMAIL`) with their own aliases, an `ILIKE` substring match, and `escapeLike` so a typed `%` or `_` is matched literally. A comment records that the join was changed to compare uuid columns directly (Sprint 14) because text casts made the planner scan `tbl_user` on every page.

## Caching

Every KPI and chart route goes through one in memory `Map` on the service, 60 seconds per key, cleared completely once it holds 50 entries. Keys include the route name, the window and the owner scope (and the asking admin's email for `owner=mine`). It is per process, so two instances can answer slightly differently for up to a minute. The default window ends at the start of the current minute so that the key stays stable for that minute.

## Data health

`GET /stats/health` runs the summary, the daily sales series, listing integrity, the order status mix, poller status, a count of filled orders and a count of SOLD history events for the window, then hands them to `buildHealthChecks` in `data-health.ts`, a pure function with its own spec. It returns eight checks, each `hard`, `soft` or `info` with `pass`, `warn` or `fail`: the one hard check is that the sales buckets add up exactly to the summary count, volume and fees. The soft ones are volume equals fees plus seller receives, filled orders and SOLD events within 5 percent of sales, active status count not below active listings (the gap is orders waiting for the expiry sweep), no orphan history events, poller healthy with no open anomalies. The info check says whether the window is aligned to UTC midnight. A failing hard check is logged as a warning. The file says its names match `scripts/reconcile-stats.mjs`, but no such script exists in the repository at `9fafee5f`.

## Poller admin controls

`PollerAdminController` (`/admin/marketplacev2/poller`, class level `AccessTokenGuard` plus `SuperAdminAccessGuard`) is where an admin acts on the poller described in notes 08 and 09.

`GET /anomalies?resolved=false&page=&limit=` lists rows from `tbl_marketplacev2_poller_anomaly`, newest first, open ones by default. The result is `{ data, total, page, limit }`, not the usual `paginationInfo` shape. The three anomaly kinds are `fill_verification_mismatch` (a Seaport fill for one of our orders did not match the stored order, so the fill was not recorded), `deterministic_log_skip` (a log that will always fail was skipped so the cursor could move) and `reorg_detected` (the stored block hash at the cursor no longer matches, and the poller halts). `PollerAnomalyService.record` upserts on `dedupeKey`, so an anomaly that recurs, for example after a rewind replays its blocks, reopens.

`PATCH /anomalies/:id/resolve` (id must be a uuid) sets `resolvedAt` and `resolvedBy` to the admin's `userId` from the token. 404 when the id does not exist; resolving twice is a no op success.

`POST /cursor/rewind` with body `{ lastProcessedBlock }` additionally requires `SuperAdminOnlyGuard`, so a plain Admin is refused. The comment gives the reason: a replay "can re-send seller emails". `ChainEventSourcePollerService.setCursor` (`chain-event-source-poller.service.ts` line 244) only moves backwards. It refuses a value that is not a safe non negative integer, a value below `POLLER_START_BLOCK_POLYGON - 1`, and any value not strictly behind the current cursor. It takes the same Postgres advisory lock as a poller tick (`POLLER_TICK_LOCK`), so it answers 409 "a poller tick is in progress on some instance - retry shortly" if a tick is running anywhere, fetches the target block from the RPC to store its hash (keeping the reorg check meaningful), updates the single cursor row and logs `poller cursor REWOUND from X to Y by admin <userId>`. The next tick re reads from `lastProcessedBlock + 1`. Replaying is safe because every apply is idempotent, but nothing already applied is undone, which is why the comment says to check open anomalies first. Rewinding is also the documented recovery after a `reorg_detected` halt.

## Tests

The module has thirteen spec files, about 175 tests in total, the largest being `marketplacev2-management.service.spec.ts` with 92. Most use a mocked query builder that records `andWhere` calls, which is worth knowing because it is exactly why the two bugs below were not caught.

## Bugs and gaps found while reading

Identity masking does nothing on the three Insights list routes. `maskIdentities` (`audience.ts` line 37) only walks values whose prototype is exactly `Object.prototype`. But `adminListWatchlist`, `adminListListingHistory` and `adminListTransactions` return `paginateResponse(...)`, which is `new ResultResponse(...)` (`src/@core/utils/helper.ts` line 14), a class instance, and listing history and transaction rows are TypeORM entity instances too. So `stripHidden` returns the whole object untouched, and a `marketing` caller of `GET /watchlist`, `/listing-history` and `/transactions` (controller lines 117, 125, 133) receives `userId`, `orderHash`, `txHash`, `buyer` and `seller` wallets. Only the emails are missing, because the service skips the email lookup for Insights. The spec `audience.spec.ts` tests `maskIdentities` only on plain object literals, so it passes. Converting with `instanceToPlain` or `JSON.parse(JSON.stringify(...))` before stripping, or relaxing the prototype check, would fix it.

The owner filter is silently dropped on several stats queries. The pattern is `.andWhere(ownerSql(...))` followed later by `.where(...)` on the same query builder. In TypeORM, `where()` replaces every condition added before it, so the owner condition disappears. That affects the active listings figure in the summary (owner condition at service line 551, reset at 554), sales totals (622, reset 627), the sales chart (657, reset 662), time to sale (949, reset 952), listing events (1032, reset 1036) and the order status chart when a window is sent (702, reset 708). The result is that `owner=mine`, `owner=marketing` or a user id shows platform wide numbers on those figures while other figures on the same screen are correctly scoped. Putting the owner condition after the `where`, or turning the later `where` into `andWhere`, would fix it. (The order status mix without a window, the watcher count and top watched are correctly scoped.)

Smaller points. `summary.poller.openAnomalies` is always platform wide, which is probably intended. The anomaly list's controller fallback `limit ?? 50` never applies because the DTO default is 10. `SuperAdminAccessGuard` overwrites `request.user` with its own decoded payload, so whatever `AccessTokenGuard` set is replaced, harmless today because both decode the same token.
