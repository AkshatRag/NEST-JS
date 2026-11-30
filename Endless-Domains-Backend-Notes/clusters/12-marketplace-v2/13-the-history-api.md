# The history API: `GET /api/v1/marketplacev2/history/get-all`

## What this file covers, and where it came from

This note did not exist in the 2 October 2026 version of the folder. The history module arrived on `uat` in commit `bd232ac6` on 19 October 2026 ("Added new history api and added new parameters in the builder profile api"), and was merged as part of the late October pull that ends at `9fafee5f` (pull request #993, 22 October 2026). It lives in a brand new folder, `src/components/marketplacev2/history/`, with five source files and three spec files:

| File | What it is |
|---|---|
| `history.module.ts` | Nest module, registers three repositories, one controller, one service |
| `history.controller.ts` | One route, `GET marketplacev2/history/get-all` |
| `history.service.ts` | All the logic: four "buckets", filters, facets, merge and pagination |
| `dto/history-query.dto.ts` | Query string validation |
| `dto/history-item.dto.ts` | The response shape (three TypeScript interfaces, not classes) |
| `history.service.spec.ts`, `history.controller.spec.ts`, `dto/history-query.dto.spec.ts` | Tests, described at the end |

The short version: it is the marketplace v2 replacement for the v1 `GET /api/v1/history/get-all` feed that [cluster 03, note 09](../03-commerce-and-marketplace/09-smaller-marketplace-features-and-the-frontend-connection.md) describes. It deliberately keeps the v1 response shape (`page`, `limit`, `total`, `totalPages`, `hasPrevious`, `hasNext`, `data`, `listOfTlds`, `network`, `totals`) so the existing History screen can be pointed at it with minimal changes, but it reads only marketplace v2 tables, and it returns four kinds of row instead of v1's five: `BUY`, `SOLD`, `LISTING` and `DELIST`. v1's `PROMOTION` and bulk listing rows are not here, and the DTO says so on purpose: "PROMOTION and BULK_LISTING from the v1 history are intentionally not part of marketplacev2 yet."

If you have read [07](07-watchlist-listing-status-history-and-transactions.md), you already know the three tables this endpoint reads. The history module adds no table and writes nothing. Its own module comment says it "reads the three tables it merges directly, the same way OrderModule reads them, rather than going through their services. It writes nothing, so it has no dependency on the poller or the listing-status write paths."

## Wiring

```ts
// src/components/marketplacev2/history/history.module.ts
@Module({
    imports: [TypeOrmModule.forFeature([TransactionEntity, OrderEntity, ListingHistoryEntity])],
    controllers: [HistoryController],
    providers: [HistoryService]
})
export class HistoryModule {}
```

`HistoryModule` is added to both the `imports` and `exports` arrays of `Marketplacev2Module` in `src/components/marketplacev2/marketplacev2.module.ts`, next to `MarketDataModule`, and the root comment there now lists it: "history/ is the merged buy/sold/listing/delist read". Unlike most of this codebase, the service is injected as a concrete class (`HistoryService`), not through a string token like `'OrderServiceInterface'`. That is a small inconsistency with the rest of marketplace v2, not a bug.

## The controller and its two guards

```ts
// src/components/marketplacev2/history/history.controller.ts
@Controller('marketplacev2/history')
export class HistoryController {
    constructor(private readonly historyService: HistoryService) {}

    @ApiBearerAuth('defaultBearerAuth')
    @Get('get-all')
    @UseGuards(AccessTokenGuard, RequireVerifiedWalletGuard)
    async getAll(@Query() query: HistoryQueryDto, @Req() req: Request): Promise<Response> {
        return new Response('marketplacev2 history', await this.historyService.getAll(req.walletAddress, req.user['userId'], query));
    }
}
```

With the global `/api/v1` prefix the full path is `GET /api/v1/marketplacev2/history/get-all`. The response uses the normal house envelope, `new Response(message, data)`, so a frontend reads the payload from `.result` as usual (unlike the `/market` routes in [11](11-market-endpoints-charts-and-the-frontend.md)).

The two guards are the same pair used by `my-listings` and `my-purchases` in [06](06-browsing-orders-filters-and-cursor-pagination.md), and the class comment says why: "the buy/sold side is scoped by the verified wallet." `AccessTokenGuard` validates the Bearer JWT and puts the token's claims on `req.user`. `RequireVerifiedWalletGuard` (`src/@core/common/guards/require-verified-wallet.guard.ts`, unchanged in this pull and explained fully in [02](02-wallet-verification-and-the-verified-wallet-guard.md)) then insists that the token carries a `walletAddress` claim and a `walletVerifiedAt` timestamp no older than `WALLET_VERIFICATION_WINDOW_MS`, which is `60 * 60 * 1000`, one hour:

```ts
// src/@core/common/guards/require-verified-wallet.guard.ts
const isVerified =
    !!walletAddress &&
    typeof walletVerifiedAt === 'number' &&
    Date.now() - walletVerifiedAt <= WALLET_VERIFICATION_WINDOW_MS;

if (!isVerified) {
    throw new ForbiddenException({
        code: WalletVerificationErrorCode.WALLET_NOT_VERIFIED,
        message: 'Wallet verification is missing or has expired for this session.'
    });
}

request.walletAddress = walletAddress;
```

So, why does a read only history screen need a wallet signature from the last hour? Three of the four buckets (`BUY`, `SOLD`, `LISTING`) are looked up by wallet address, not by user id, because the transactions table stores only wallet addresses and the orders table's natural owner is the `maker` wallet. The backend needs to know which wallet to search, and it needs to be sure the caller really controls that wallet, otherwise anyone could read anyone's buying and selling history by claiming an address. The guard is what turns "a wallet address" into "a wallet this caller proved they own", and it hands that address to the controller as `req.walletAddress`. The one hour window is not specific to history; it is the product decision of 15 September 2026 recorded in the guard's comment, which made wallet verification last exactly as long as the one hour access token. When the window has passed, the endpoint answers 403 with `code: 'WALLET_NOT_VERIFIED'`, and the frontend must run the nonce and prove wallet flow from [02](02-wallet-verification-and-the-verified-wallet-guard.md) again before retrying.

The `userId` also passed to the service comes from `req.user['userId']`, the normal JWT claim. It is used for only one bucket, `DELIST`, as explained below.

## The query DTO and its validation

```ts
// src/components/marketplacev2/history/dto/history-query.dto.ts
export const HISTORY_TYPES = ['BUY', 'LISTING', 'SOLD', 'DELIST'] as const;
export type HistoryType = (typeof HISTORY_TYPES)[number];

export const HISTORY_MAX_LIMIT = 100;

export class HistoryQueryDto {
    @IsOptional()
    @IsIn(HISTORY_TYPES)
    type?: HistoryType;

    @IsOptional()
    @Transform(({ value }) => (typeof value === 'string' ? value.replace(/^\./, '').toLowerCase() : value))
    @Matches(/^[a-z0-9-]+$/, { message: 'tld must contain only letters, digits and hyphens' })
    tld?: string;

    @IsOptional()
    @IsString()
    network?: string;

    @IsOptional()
    @IsString()
    @MaxLength(100)
    search?: string;

    @IsOptional()
    @Transform(({ value }) => (typeof value === 'string' ? value.toUpperCase() : value))
    @IsIn(['ASC', 'DESC'])
    sort?: 'ASC' | 'DESC';

    @IsOptional()
    @Type(() => Number)
    @IsInt()
    @Min(1)
    page?: number;

    @IsOptional()
    @Type(() => Number)
    @IsInt()
    @Min(1)
    @Max(HISTORY_MAX_LIMIT)
    limit?: number;
}
```

This is a real improvement over v1, which read each query parameter with a separate `@Query('page')` string and converted it by hand. Here the global `ValidationPipe({ whitelist: true, transform: true })` from `src/main.ts` does all the work, so anything that fails comes back as a normal 400 with class validator's messages before the service runs. Parameter by parameter:

| Parameter | Default | Rule | Meaning |
|---|---|---|---|
| `type` | all four | exactly `BUY`, `LISTING`, `SOLD` or `DELIST`, case sensitive (the spec confirms `buy` is rejected, as are `PROMOTION` and `BULK_LISTING`) | Which bucket to return. Only one value at a time |
| `tld` | none | leading dot stripped, lowercased, then must match `^[a-z0-9-]+$` | So `bn`, `.bn` and `BN` all mean the same thing. The strict pattern is what lets the service build a `LIKE` without escaping |
| `network` | none | any string | Despite the name, it is compared with the NFT contract address (`tokenContract`), case insensitively. It is not a chain name |
| `search` | none | string, at most 100 characters | Case insensitive substring match on the domain name, with `%`, `_` and `\` escaped |
| `sort` | `DESC` | uppercased, then `ASC` or `DESC` | Newest first by default |
| `page` | 1 | integer, at least 1, no maximum | 1 based page number |
| `limit` | 10 | integer from 1 to 100 | Rows per page |

There is no date range parameter, no wallet parameter and no user parameter. Who the history belongs to comes only from the token.

## The four buckets

The service's class comment is the clearest summary of where each row type comes from:

```ts
// src/components/marketplacev2/history/history.service.ts
/**
 * - BUY:     tbl_marketplacev2_transactions where the caller is the buyer
 * - SOLD:    tbl_marketplacev2_transactions where the caller is the seller
 * - LISTING: tbl_marketplacev2_orders where the caller is the maker and the order is active
 * - DELIST:  tbl_marketplacev2_listing_history CANCELLED events for the caller's user
 */
```

Each bucket is built by `buildBucket(type, scope)`, which returns a TypeORM query builder already restricted to the caller's rows, plus the names of three columns the shared filter and sort code needs, because the tables name them differently. Here is the switch, lightly trimmed:

```ts
// src/components/marketplacev2/history/history.service.ts
case 'BUY':
    qb: this.transactionRepository.createQueryBuilder('t')
        .where('LOWER(t."buyer") = LOWER(:walletAddress)', { walletAddress: scope.walletAddress })
        .andWhere('t."transactionType" = :saleType', { saleType: TransactionType.SALE }),
    timeColumn: 't."occurredAt"'
case 'SOLD':
    qb: this.transactionRepository.createQueryBuilder('t')
        .where('LOWER(t."seller") = LOWER(:walletAddress)', { walletAddress: scope.walletAddress })
        .andWhere('t."transactionType" = :saleType', { saleType: TransactionType.SALE }),
    timeColumn: 't."occurredAt"'
case 'LISTING':
    qb: this.orderRepository.createQueryBuilder('o')
        .where('LOWER(o."maker") = LOWER(:walletAddress)', { walletAddress: scope.walletAddress })
        .andWhere('o."status" = :activeStatus', { activeStatus: OrderStatus.ACTIVE }),
    timeColumn: 'o."createdAt"'
case 'DELIST':
    qb: this.listingHistoryRepository.createQueryBuilder('h')
        .leftJoin(OrderEntity, 'o', 'o."orderHash" = h."orderHash"')
        .where('h."userId" = :userId', { userId: scope.userId })
        .andWhere('h."eventType" = :cancelled', { cancelled: ListingEventType.CANCELLED }),
    timeColumn: 'h."occurredAt"'
```

In plain words:

`BUY` is every row in `tbl_marketplacev2_transactions` where the verified wallet is the `buyer`. Those rows are written only by the on chain poller when it applies a Seaport `OrderFulfilled` event for one of our orders ([09](09-applying-seaport-and-domain-events.md)), so a BUY row is always a confirmed, on chain sale. `transactionType = 'SALE'` is the only value the enum has today, so that filter is future proofing. The time is the block timestamp of the fill (`occurredAt`).

`SOLD` is the same table from the other side, where the verified wallet is the `seller`. This is the first endpoint that reads the seller side of the transactions table; at the October baseline note 07 pointed out that `idx_marketplacev2_transactions_seller_occurred_at` existed with nothing reading it.

`LISTING` is every row in `tbl_marketplacev2_orders` where the verified wallet is the `maker` and `status` is exactly `active`. It is a snapshot of what you have listed right now, not a log of every listing you ever made, and the time shown is the order's `createdAt`. It filters on `status` alone, not on the "servable" rule from [05](05-cancel-expiry-and-the-listing-expiry-scheduler.md), so an order whose `endTime` passed a few minutes ago but which the five minute expiry sweep has not reached yet still shows as a LISTING.

`DELIST` is every `CANCELLED` row in `tbl_marketplacev2_listing_history` for the caller's `userId`, left joined to the orders table to pick up the price. It is the one bucket scoped by user instead of wallet, and the service's comment says why: "DELIST is scoped by userId, like listing-history, because the listing history has no wallet column." Two kinds of event write a `CANCELLED` row: the off chain soft cancel through `POST /marketplacev2/orders/:orderHash/cancel` (`order.service.ts`, `txHash: null`), and an on chain Seaport `OrderCancelled` seen by the poller (`seaport-event-application.service.ts`, `txHash: log.transactionHash`). Both appear in this bucket.

Every comparison against a wallet address uses `LOWER(...) = LOWER(...)`, so checksummed and lowercase addresses match. For the transactions table, commit `e04edd3c` declared two expression indexes for exactly this (`idx_marketplacev2_transactions_seller_lower` and `idx_marketplacev2_transactions_buyer_lower`, with `synchronize: false`). Their comment says they are "created by docs/MPV2_ADMIN/sql/sprint14-expression-indexes.js", but no file at that path is tracked in the repository at `9fafee5f`, so whether those indexes exist in a given database depends on someone having run a script that is not in the repo. The orders table has no `LOWER(maker)` index, so the LISTING bucket's `LOWER(o."maker")` cannot use the existing `maker` based indexes.

### Why some buckets use the wallet and one uses the user

This mix has a visible consequence. A user who has linked two wallets and verified wallet A this session sees BUY, SOLD and LISTING rows for wallet A only, but sees DELIST rows for every listing they cancelled from either wallet, since the cancel was recorded under their user id. And because the off chain cancel path records the history row under the caller's `userId` rather than the order's stored `userId` (the bug [05](05-cancel-expiry-and-the-listing-expiry-scheduler.md) already lists), a DELIST row lands in whichever account pressed cancel. In practice most users have one wallet and one account, so this rarely shows, but it is worth knowing when a support ticket says "my history is missing something".

## Filters

```ts
// src/components/marketplacev2/history/history.service.ts
private applyFilters(bucket: BucketQuery, filters: HistoryFilters): BucketQuery {
    if (filters.tld) {
        // Domain names are validated to [a-z0-9-] labels by the DTO, so this LIKE has no wildcards to escape.
        bucket.qb.andWhere(`LOWER(${bucket.domainColumn}) LIKE :tldSuffix`, { tldSuffix: `%.${filters.tld}` });
    }
    if (filters.search) {
        bucket.qb.andWhere(`${bucket.domainColumn} ILIKE :search`, { search: `%${escapeLike(filters.search)}%` });
    }
    if (filters.network) {
        bucket.qb.andWhere(`LOWER(${bucket.contractColumn}) = LOWER(:network)`, { network: filters.network });
    }
    return bucket;
}
```

All three values go in as bound parameters, never interpolated into the SQL, so there is no injection risk. The column names that are interpolated (`bucket.domainColumn`, `bucket.contractColumn`) are constants from `buildBucket`, not user input. The `tld` filter is a suffix match on the full domain name (`%.bn`), not a comparison with a `tld` column, because only the orders table has one. `escapeLike` backslash escapes `\`, `%` and `_`, so searching for `a_b` matches the literal text rather than "a, any character, b". The spec "matches search case-insensitively and escapes LIKE wildcards" checks this.

## Pagination, merging and the totals

This is the most interesting part of the module, and it is a good small lesson in paginating across several tables.

```ts
// src/components/marketplacev2/history/history.service.ts
async getAll(walletAddress: string, userId: string, query: HistoryQueryDto): Promise<HistoryResultDto> {
    const page = query.page ?? 1;
    const limit = query.limit ?? 10;
    const skip = getPaginationSkipByPageAndLimit(page, limit);
    const direction = query.sort ?? 'DESC';
    const scope: HistoryScope = { walletAddress, userId };
    const filters: HistoryFilters = { tld: query.tld, search: query.search, network: query.network };
    const requestedTypes: HistoryType[] = query.type ? [query.type] : [...HISTORY_TYPES];

    // Each bucket returns its own top (skip + limit) rows, so the merged
    // list below always contains the true global top (skip + limit).
    const buckets = await Promise.all(requestedTypes.map((type) => this.fetchBucket(type, scope, filters, direction, skip + limit)));

    const sign = direction === 'ASC' ? 1 : -1;
    const merged = buckets.flatMap((bucket) => bucket.rows).sort((a, b) => sign * (a.occurredAt.getTime() - b.occurredAt.getTime()));

    const total = buckets.reduce((sum, bucket) => sum + bucket.total, 0);
    const totalPages = Math.ceil(total / limit);
    const totals = await this.countUnfilteredTotals(scope);

    return {
        page, limit, total, totalPages,
        hasPrevious: page > 1,
        hasNext: page < totalPages,
        data: merged.slice(skip, skip + limit),
        listOfTlds: unique(buckets.flatMap((bucket) => bucket.tlds)),
        network: unique(buckets.flatMap((bucket) => bucket.networks)),
        totals
    };
}
```

Here is the idea, with numbers. Suppose you ask for page 3 with limit 10, so you want global rows 21 to 30 in time order. Whatever those ten rows are, each of them is, within its own bucket, no lower than position 30, because nothing below position 30 in a bucket can beat thirty rows from the merged list. So it is enough to ask every bucket for its own first 30 rows (`skip + limit`), put the at most 120 rows together, sort them by time, and slice positions 20 to 29. That is exactly what the code does, and it is correct. The v1 history service, by contrast, loads every matching row from five tables, merges them all in memory and slices at the end; the class comment points out the difference: "Nothing is loaded in full, unlike v1."

The cost grows with the page number, though. Page `p` makes every bucket fetch `p * limit` rows, and `page` has no `@Max`. A request for `page=100000&limit=100` asks each of four buckets for up to ten million rows. For a normal user's history that just returns everything they have, which is small, so this is mostly theoretical today, but it is unbounded in principle. Offset pagination's usual drift also applies: if a sale lands between your page 1 and page 2 requests, the rows shift by one.

`fetchBucket` runs three queries per bucket in parallel: a `getCount()` of the filtered rows (for `total`), the filtered and ordered rows with `.limit(fetchLimit)` read through `getRawMany()`, and a facet query (below). On top of that `countUnfilteredTotals` runs four more counts. So a default call with no `type` makes sixteen database queries, and a call with one `type` makes seven. They run concurrently through `Promise.all`, but they do not share a transaction, so the counts and rows are not one consistent snapshot. For a history screen that is fine.

`total`, `totalPages`, `hasPrevious` and `hasNext` describe the filtered result for the requested type or types. `totals` is different on purpose: it always counts all four buckets for the caller, ignoring `type`, `tld`, `search` and `network`. That is what lets the frontend show "Buy (12) Listing (3) Sold (5) Delist (2)" tab badges that do not change as the user types in the search box. The spec "returns only BUY rows for type=BUY but still reports totals for every bucket" pins that. Note that `totals` has four keys, `buyTotal`, `listingTotal`, `delistTotal` and `soldTotal`; v1 also had `promotionTotal`, and a frontend reusing v1 types should treat it as absent.

Rows with the same `occurredAt` have no tie breaker, neither in the per bucket `ORDER BY` nor in the JavaScript sort, so equal timestamps (two sales in one Polygon block) can come back in a different order on different requests, which in rare cases shows a row on two pages or on none. Adding a secondary sort on `orderHash` would fix it.

## The facets: `listOfTlds` and `network`

```ts
// src/components/marketplacev2/history/history.service.ts
/** Distinct (tld, token contract) pairs for the filtered rows of one bucket - feeds listOfTlds and network. */
private async buildFacets(type: HistoryType, scope: HistoryScope, filters: HistoryFilters) {
    const bucket = this.applyFilters(this.buildBucket(type, scope), filters);
    const tldExpression = `LOWER(regexp_replace(${bucket.domainColumn}, '^.*\\.', ''))`;
    return bucket.qb
        .select([`${tldExpression} AS "tld"`, `${bucket.contractColumn} AS "tokenContract"`])
        .distinct(true)
        .getRawMany<{ tld: string; tokenContract: string }>();
}
```

The regular expression strips everything up to the last dot, so `fox.crypto` becomes `crypto`. The facets are computed from the filtered rows of the requested buckets only, which the spec "builds listOfTlds and network from the filtered rows only" confirms is intended. The practical effect for a frontend is that once the user picks `tld=crypto`, `listOfTlds` comes back as just `["crypto"]`, so a dropdown populated from the latest response collapses to one option. If you want the dropdown to keep all choices, populate it from the first unfiltered response and keep it. `network` values are raw contract addresses exactly as stored, so the same contract could in principle appear twice in different letter cases, since `unique()` is a plain `Set`.

## The response row

```ts
// src/components/marketplacev2/history/dto/history-item.dto.ts
export interface HistoryItemDto {
    type: HistoryType;
    orderHash: string;
    domainName: string;
    tld: string;
    tokenId: string;
    tokenContract: string;
    seller: string | null;
    buyer: string | null;
    priceUsdt: string | null;
    feeUsdt: string | null;
    sellerUsdt: string | null;
    txHash: string | null;
    occurredAt: Date;
}
```

Every row has every key; a field a bucket cannot know is `null`, never missing. The spec "returns the item shape with every key present" checks that. What each bucket puts in each field:

| Field | BUY and SOLD | LISTING | DELIST |
|---|---|---|---|
| `orderHash` | the filled order | the active order | the cancelled order |
| `seller` | transaction's `seller` | order's `maker` | joined order's `maker` |
| `buyer` | transaction's `buyer` | always `null` | always `null` |
| `priceUsdt`, `feeUsdt`, `sellerUsdt` | from the transaction | from the order | from the joined order (`null` only if the order row were missing) |
| `txHash` | the fill transaction | always `null` | `null` for an off chain cancel, the cancel transaction hash for an on chain Seaport cancel |
| `occurredAt` | block timestamp of the fill | order `createdAt` | history row's `occurredAt` (request time for off chain, block time for on chain) |
| `tld` | computed in JavaScript as the text after the last dot of `domainName` | same | same |

The three money fields are strings holding integer USDT minor units with six decimals, the same convention as every other price in marketplace v2 (`order.entity.ts` and `transaction.entity.ts` both say "Integer minor units, 6dp"). So `"25000000"` means 25 USDT and `"2500000"` means 2.5. They are Postgres `bigint` columns read with `getRawMany`, which skips the entity transformers, but node postgres already returns `bigint` as a string, so the type is the same either way. Do not run them through `Number()` and divide carelessly; for display, `Number(value) / 1e6` is fine at these sizes, and for arithmetic a decimal library or `BigInt` is safer. Remember that `sellerUsdt + feeUsdt = priceUsdt`, enforced when the order was created.

One correction to the code's own comment. The interface comment in `history-item.dto.ts` says "DELIST: txHash is null (off-chain cancel)". That is only true for cancels made through our API. The poller's `applyOrderCancelled` records `CANCELLED` with `txHash: log.transactionHash`, and the DELIST query selects `h."txHash"` straight through, so a DELIST row for an on chain cancel does carry a transaction hash. A frontend should handle both: show a block explorer link when `txHash` is present, and "removed from Endless Domains" when it is not.

`occurredAt` is serialised by Nest as an ISO string, so on the client it is a string, not a `Date`. The listing history table stores it as `timestamp` without time zone, like the rest of marketplace v2.

## What the endpoint does not do

These are limits of the current code, not bugs, and they are worth knowing before you design a screen on top of it.

Only one `type` per call, or all four. You cannot ask for "BUY and SOLD" together; the DTO is a single `@IsIn`, not an array.

No date range. There is no `from` or `to` parameter, so "last 30 days" has to be done by paging until `occurredAt` is old enough.

No summary. `totals` are counts only; there is no total spent, total earned, or fees paid. A "you earned X USDT" figure would have to be summed on the client from the SOLD rows, page by page.

LISTING is current state only. A listing that later sold, expired, was invalidated or was cancelled disappears from the LISTING bucket. Sold ones reappear as SOLD and cancelled ones as DELIST, but expired and invalidated listings (listing history `EXPIRED`, `INVALIDATED` and the new `REACTIVATED` events) appear nowhere in this feed, so from the user's point of view they simply vanish.

No transfers, no promotions, no bulk listings, as the service comment says: "Transfers and promotions are not part of this endpoint yet."

The wallet is fixed by the session. To see another linked wallet's purchases, the user has to verify that wallet, which replaces the claim in the token.

## The tests

`dto/history-query.dto.spec.ts` runs the real class validator against the DTO: a valid query normalises `.BN` to `bn` and `desc` to `DESC`; an empty query is valid; `PROMOTION`, `BULK_LISTING` and lowercase `buy` are rejected; a `tld` containing a wildcard or space is rejected; a bad `sort` is rejected; `limit=101` and `page=0` are rejected.

`history.controller.spec.ts` has one test, checking that the controller passes `req.walletAddress`, `req.user.userId` and the query to the service and wraps the result in `Response`.

`history.service.spec.ts` is the substantial one, thirteen tests over an in memory fake query builder that understands the WHERE clauses the service writes. It covers merging all four buckets newest first, paging across buckets with the right flags, asking each bucket for only `skip + limit` rows, ASC order, `type=BUY` with full totals, LISTING showing only active orders with null `txHash` and `buyer`, DELIST taking its price from the joined order, the tld, search and network filters, facets from filtered rows only, an empty history, and the full row shape. Because the query builder is faked, none of these tests touch Postgres, so they prove the service's logic but not that the SQL fragments (the `regexp_replace`, the `LOWER` comparisons, the left join) actually run. No guard metadata test exists for this controller in the way `health-routes.guards.spec.ts` pins the poller routes, so nothing would fail if someone removed `RequireVerifiedWalletGuard` from it.

## Frontend note

For a React History page, the flow is: make sure the session has a fresh wallet proof (if any v2 call returns 403 with `WALLET_NOT_VERIFIED`, run the prove wallet flow and retry), call `GET /api/v1/marketplacev2/history/get-all?page=1&limit=10` once with no filters to get the tab counts from `result.totals` and the dropdown options from `result.listOfTlds` and `result.network`, then refetch with `type`, `tld`, `search` and `page` as the user changes tabs and filters. Keep the dropdown options from that first call, since filtered responses narrow them. Format the three price fields by dividing by one million, render `occurredAt` from the ISO string, show a transaction link only when `txHash` is not null, and do not expect a `PROMOTION` tab or a `promotionTotal` like the v1 screen had. Because `type` takes one value, an "All" tab is simply the call without `type`.
