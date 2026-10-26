# 14. Marketplace V2 Email Notifications

## What arrived and when

Until early October 2026 marketplace v2 sent no email at all. A seller could list, a buyer could fill, a listing could expire, and nobody heard about it except through the frontend. Commit `72013ea6` ("Added new email notification functionality in marketplace v2", 9 October 2026) added a new folder, `src/components/marketplacev2/notification`, and wired it into the order service and both poller application services. Later commits rewrote the copy (`ba82db26` on 13 October, `61725ada` and `21c86120` on 19 October) and added the "listing ended" emails for cancels and invalidations (the code calls this Sprint 5). This note covers the whole thing as it stands at `uat` commit `9fafee5f` (22 October 2026).

The single most important design decision is written at the top of `marketplace-email.service.ts`: the service "adds no new mail type". It builds the same DTOs the v1 marketplace already used and emits the same event constants (`LISTING_SUCCESS`, `DOMAIN_PURCHASED_BUYER`, `DOMAIN_SOLD_SELLER`, `EMAIL_NOTIFICATION_WATCHLIST`), so the existing `@OnEvent` handlers in `src/@core/utils/events/handlers/user.event.ts` and the existing Handlebars partials do the actual sending. If you already read the [shared mail note in cluster 10](../10-ai-and-infra-utilities/06-shared-utilities-retry-http-mail-events.md), the pipeline after `eventEmitter.emit(...)` is exactly the one described there. Marketplace v2 only decides who gets what, with which words.

## The module and its two services

`NotificationModule` (`notification/notification.module.ts`) registers two providers by string token, `MarketplaceEmailRecipientsServiceInterface` and `MarketplaceEmailServiceInterface`, and exports only the second. It is imported by both `OrderModule` and `PollerModule`, which are sibling modules that do not depend on each other, the same shape as `ListingStatusModule`. It reads `tbl_user`, `tbl_wallet_address` and `tbl_marketplacev2_watchlist` through its own `TypeOrmModule.forFeature(...)` repositories rather than importing the v1 user or wallet modules, so it adds no module level dependency on v1 code. `EventEmitter2` comes from the global `EventEmitterModule.forRoot()` in `app.module.ts`.

`MarketplaceEmailRecipientsService` turns "a user id", "a wallet" or "a watched token" into someone with an email address. Four methods.

| Method | What it does |
|---|---|
| `resolveByUserId(userId)` | Reads `id, email, name` from `tbl_user`. Returns `null` (and logs one warn) when the user is missing or has no email. |
| `resolveUserIdByWallet(wallet)` | Exact match on `tbl_wallet_address.walletAddress` first (an indexed lookup, the column is unique), then a `LOWER(...) = LOWER(...)` fallback only on a miss, because a checksummed address and a lowercase one would otherwise silently not match. The comment explains it deliberately does not change the shared `WalletRepoInterface`, since v1 relies on its exact match lookup. |
| `resolveByWallet(wallet)` | The two above chained. |
| `resolveWatchers(tokenContract, tokenId, excludeUserIds)` | Every distinct `userId` on the watchlist for that token, minus the excluded ids, then one `In(...)` query for their users. Users without an email are skipped with a warn. |

The rule throughout is that an unreachable recipient is expected, never an error. A wallet only user has no email, and that is fine.

`MarketplaceEmailService` is the "single owner of every marketplacev2 email". Its contract, quoted from the class comment, is that no public method ever rejects or throws, callers invoke it only after their database transaction has committed, and there is no on or off flag. Whether a message really leaves the building is decided by the mail provider configuration of each environment, not by this code. That last point matters for you as a frontend developer testing on `uat`: if the environment has working SendGrid credentials, real users on `uat` get real emails.

## Which event sends which email to whom

The interface file numbers the emails (1, 3, 4, 5, 6, then N1 to N6 for the later sprint). Here they are against the code that triggers them.

| Trigger (write site) | Method | Recipient | Event constant and template | Subject |
|---|---|---|---|---|
| `OrderService.create` after the insert commits (`order.service.ts` around line 779) | `notifyListed` | seller, by `userId` | `LISTING_SUCCESS`, `listing-success.hbs` | "Your domain has been successfully listed!" |
| Poller `OrderFulfilled` applied (`seaport-event-application.service.ts` around line 214) | `notifySold` | buyer by wallet, seller by `userId` or else maker wallet | `DOMAIN_PURCHASED_BUYER` and `DOMAIN_SOLD_SELLER` | "Your purchase is successful!" and "Your domain has been successfully sold!" |
| same place, line 237 | `notifyWatchersSold` | everyone watching that token, except the buyer and the seller | `EMAIL_NOTIFICATION_WATCHLIST` | "A Domain in Your Watchlist Was Just Sold!" |
| Expiry sweep moves a row active to expired (`order.service.ts` around line 600) | `notifySellerListingEnded` with reason `EXPIRED` | seller | watchlist template | "Your listing for X has expired" |
| same place | `notifyWatchersExpired` | watchers except the seller | watchlist template | "A Listing in Your Watchlist Has Expired" |
| `POST /watchlist` inserts a genuinely new row (`watchlist.service.ts` line 49) | `notifyWatchlistAdded` | the user who added it | watchlist template | "X is now on your watchlist" |
| API soft cancel (`order.service.ts` line 845) and poller `OrderCancelled` | `notifyListingEnded` with `CANCELLED` | seller, and watchers | watchlist template | "Your listing for X has been cancelled" and "A domain on your watchlist is no longer listed" |
| Poller NFT `Transfer` invalidates (`domain-event-application.service.ts` line 201) | `notifyListingEnded`, `INVALIDATED` / `OWNER_CHANGED` | seller and watchers | watchlist template | "Your listing for X is no longer valid" |
| Poller `ApprovalForAll` revocation (same file, line 297) | `notifyListingEnded`, `INVALIDATED` / `APPROVAL_REVOKED`, one entry per order | seller once, watchers per domain | watchlist template | "Your marketplace listings are no longer valid" |
| Poller `CounterIncremented` (seaport file, line 428) | `notifyListingEnded`, `INVALIDATED` / `COUNTER_INCREMENTED` | seller and watchers | watchlist template | singular or plural "no longer valid" |

A few details worth carrying away from that table.

Every write site only emails when its own conditional update really changed a row. The fill path checks `result.affected`, the cancel path sets a `cancelledNow` flag, the revocation path uses the rows returned by `RETURNING`. That is the replay guard. Because the poller can reprocess a block (after a restart, or after an admin cursor rewind, see [note 15](15-marketplace-v2-admin-apis.md)), an email tied to a state change rather than to "I saw this log" is what stops duplicates. The one honest caveat is the comment on the rewind endpoint itself, which says "a replay can re-send seller emails". I could not find the exact path that would do it, since every site I read is behind an affected rows check, so treat that comment as the authors being cautious rather than as a known bug.

An expiry sends two different emails on purpose. The seller gets the generic "listing ended" email with reason `EXPIRED`, but watchers get the older, dedicated "expired" copy through `notifyWatchersExpired`, not the generic "no longer listed" one. The comment at the call site says this was kept from Sprint 4.

`notifySellerListingEnded` groups its input by seller (user id, or lowercased wallet), reason and invalid reason, so one approval revocation that kills fifty listings sends the seller one email listing all fifty domains, not fifty emails. Watchers are still emailed per domain.

`notifyWatchlistAdded` needs a domain name, but the watchlist table stores only contract and token id. `WatchlistService.notifyAdded` takes the name from the newest order for that token, and if the token has never been listed, no email is sent at all. Note that `notifyAdded` is awaited inside the add request (it does one extra `findOne`), even though the email itself is fire and forget.

Watcher fan out goes through `emitInChunks`, which emits 50 events at a time (`WATCHER_EMAIL_BATCH_SIZE`) and yields to the event loop with `setImmediate` between chunks, so a very popular domain cannot stall a poller tick or the expiry sweep.

## How "never throws" is actually achieved

This is a nice pattern to learn because it shows up whenever a side effect must never break a main flow. There are three layers.

```ts
// marketplace-email.service.ts, the one place the guarantee lives
private async guarded(label: string, work: () => Promise<void>): Promise<void> {
    try {
        await work();
    } catch (err) {
        this.customLoggerService.error(`marketplacev2 email ${label} failed: ...`);
    }
}
```

Every public method wraps its body in `guarded`. Inside, `safely` wraps each sub step (the buyer lookup, the seller lookup) so a failure in one costs only that step, which is why a buyer with no account does not stop the seller's "sold" email. Finally, every call site does `void service.notifyX(...).catch(() => undefined)` inside a `try { } catch { }` that only exists to guard a synchronous throw. `notifyListingEnded` in `util/notify-listing-ended.util.ts` packages that last layer for the "ended" cases: it fires the seller and watcher methods without awaiting either and can never reject into the caller.

The `void` keyword there is not decoration. It tells TypeScript and the linter "I am deliberately not awaiting this promise", which is exactly what you want for a side effect that must never delay or roll back the database transaction that came before it.

## The facts objects

`dto/marketplace-email-facts.ts` defines plain interfaces the write sites pass in: `ListedOrderFacts`, `SoldOrderFacts`, `ExpiredOrderFacts`, `WatchlistAddedFacts` and `ListingEndedFacts`. The comment is explicit that these are "already committed facts", no entities and no `EntityManager`, because the transaction is closed by the time the notifier runs. Two fields are worth noticing. `sellerUserId` can be `null` for orders written before `userId` existed on the order table, which is why every seller lookup falls back to the maker wallet. And `occurredAt` on a sale is the block timestamp, never the time the poller happened to process it.

## Formatting money and names

`util/email-format.util.ts` is small and very careful.

`formatUsdt(minorUnits)` turns the six decimal integer string the order table stores into something like `1,250.00`, using only `BigInt` and string operations, never a JavaScript number, so nothing loses precision. It floors to cents rather than rounding, so an email can never tell a seller they received more than they did, with one deliberate exception: any positive amount below one cent shows as `0.01`, so a real price never reads as zero. Anything that is not a plain non negative integer string renders `0.00` instead of throwing. `formatUsdtWithLabel` appends ` USDT`. `formatChainName` maps `MARKETPLACEV2_CHAIN_ID` to `Polygon` and anything else to `Chain <id>`. `formatSaleDate` gives `08 Oct 2026` in `en-GB` style, pinned to UTC. `truncateAddress` gives `0x1234...abcd`, used as the buyer's display name in the seller's "sold" email when the buyer has no account.

The seller's "sold" email shows `soldPrice` from `priceUsdt` and `actualAmount` from `sellerUsdt`, the order's own stored amounts, never a recomputed fee. A user without a name is greeted with a bare "Hi", never with their email address (`displayName` at the bottom of the service).

## The email bodies, and why escaping matters here

The four shared partials take structured fields, but the watchlist template, `email-notification-watchlist.hbs`, renders a pre built HTML body with a Handlebars triple stash, `{{{emailBodyContent}}}`, which means no escaping at all. So `util/email-body.util.ts` builds that HTML itself, and the first function in the file is `escapeHtml`, which escapes the five significant characters. Every interpolated value (domain names, names, transaction hashes) goes through it before being placed in the body, and the heading strings are fixed text written in that file. This is the right instinct: whenever a template prints raw HTML, the code that builds the HTML owns escaping.

The builders are `buildWatcherSoldBody`, `buildWatcherExpiredBody` (both ported from v1, with v1's "Hi Name,," double comma fixed), `buildWatchlistAddedBody`, `buildSellerEndedBody(reason, invalidReason, domains, txHash)` and `buildWatcherEndedBody`. The seller body has four branches: cancelled, expired, approval revoked, counter incremented, and an else branch that is the owner changed case ("We noticed that X was moved out of your wallet... If you don't recognise this activity, please check your wallet security right away"). The three invalidation branches add a `Transaction: 0x...` line when a hash exists. Watchers deliberately get one neutral "no longer listed" body that does not reveal the seller's reason.

## Changes to the shared templates and DTOs

To let v2 reuse v1's partials without changing v1's output, two event DTOs and four partials in `src/@core/utils/mail/templates-v2/partials` were widened.

`ListingSuccessBodyContextDto` now accepts `blockchainTxHash: string | null` and an optional `price`. A v2 listing is an off chain signature with no transaction, so v2 passes `null`. `listing-success.hbs` now wraps the Transaction Hash row in `{{#if blockchainTxHash}}` and adds a "Listing Price" row inside `{{#if price}}`.

`DomainSoldBodyContextDto` now accepts `soldPrice` and `actualAmount` as `number | string`, and an optional `currencyLabel`. `domain-sold-seller.hbs` prints `{{soldPrice}} {{currencyLabel}}` when the label is set and the old `${{soldPrice}}` otherwise.

`listing-success.hbs`, `domain-sold-seller.hbs` and `domain-purchased-buyer.hbs` changed `Hi {{name}},` to `Hi{{#if name}} {{name}}{{/if}},`, so a missing name no longer prints "Hi ,".

`affiliate-key.hbs` gained an optional "Starts" row for `coupon.couponStartDate` (commit `0ce5f6ff`). That one is not marketplace related; it just landed in the same area.

The safety net for all this is new: `src/@core/utils/mail/templates-v2/partials-render.spec.ts` (8 tests) renders the partials with Handlebars directly and compares the v1 renders byte for byte against two snapshot files in `src/@core/utils/mail/__fixtures__/` (`listing-success.v1.html` and `domain-sold-seller.v1.html`), which were rendered before the templates were touched. That is a good technique to remember: when you widen a shared template, freeze the old output first and assert it never moves.

## Previews and the email test trigger

Most v2 emails reuse one of four existing mail types, so they could not show up as rows of their own in a list of `MailTypes`. `preview/marketplacev2-email-previews.ts` fixes that with `MARKETPLACEV2_EMAIL_PREVIEWS`, eleven named previews (`MPV2_LISTING_SUCCESS`, `MPV2_PURCHASE_BUYER`, `MPV2_SOLD_SELLER`, `MPV2_WATCHLIST_SOLD`, `MPV2_WATCHLIST_EXPIRED`, `MPV2_WATCHLIST_ADDED`, `MPV2_WATCHER_NO_LONGER_LISTED`, `MPV2_SELLER_LISTING_CANCELLED`, `MPV2_SELLER_LISTING_EXPIRED`, `MPV2_SELLER_LISTING_INVALID`, `MPV2_SELLER_LISTINGS_REVOKED`). Each carries the real subject, the real body builder output and v2 style sample data, so what an admin sends to themselves is what a user receives.

They plug into the existing developer tool under `src/@core/utils/email-test-trigger` (routes at `/api/v1/dev/email/...`, guarded by `NonProductionEmailTestGuard` plus `SuperAdminAccessGuard`, so not available when `ENV` is `production`):

`POST /dev/email/trigger` now checks `findMarketplaceV2Preview(dto.template)` first (case insensitive, dashes treated as underscores) and, on a match, uses the preview's subject, title and context, deep merged with any `payload` you send. Otherwise it falls back to the old `MailTypes` resolution.

`POST /dev/email/trigger-all` now also sends every one of the eleven previews to every recipient after the normal templates, so a single call sends noticeably more mail than before.

`GET /dev/email/templates` gained a `marketplacev2` array of `{ name, description, mailType, subject }`.

The registry's default samples for `LISTING_SUCCESS` and `DOMAIN_SOLD_SELLER` were also changed to v2 style values (`price: '1,250.00 USDT'`, string amounts and `currencyLabel: 'USDT'`).

## Tests

The notification folder has five spec files: `marketplace-email.service.spec.ts` (26 tests), `marketplace-email-recipients.service.spec.ts` (12), `marketplace-email.integration.spec.ts` (8), `util/email-format.util.spec.ts` (13) and `preview/marketplacev2-email-previews.spec.ts` (4). `order/testing/email-service.mock.ts` gives other marketplace v2 specs a ready mock of the notifier.

## What to watch for

There is no feature flag. Every environment with working mail credentials sends these emails to real addresses, including `uat`.

Emails ride on `EventEmitter2` in the same process. If the process dies between the commit and the handler running, the email is lost, and nothing records that it was ever owed. That is a conscious trade off ("email is a side effect, never a dependency"), but there is no outbox or retry.

The service comments refer to a planning file, `MPV2_EMAILS_MASTER_PLAN.md`, which is not in the repository, so you cannot read it; the rules it is quoted for are restated in the code comments.
