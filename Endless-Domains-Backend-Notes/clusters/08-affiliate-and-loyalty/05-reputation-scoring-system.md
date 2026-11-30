# 05. The Reputation Score

## Opting in requires a real domain, not just a click

Reputation tracking is opt in, and the opt in itself has a real prerequisite, `ReputationService.optIn` refuses unless the user already has a `primaryDomainId` set, and that primary domain has to be a domain the user actually owns right now, checked by re fetching it from `tbl_domain_detail_bc` for this exact user.

Until October 2026 there was a second rule on top of that, the primary domain had to be a `.og` domain, enforced in `primaryDomainSet` by splitting off the TLD:

```ts
// removed in commit 764cf04e, kept here only so older frontend code makes sense
const [, tld] = await splitDomainNameAndTLD(domain.domainName);
if (tld !== 'og') throw new BadRequestException('Primary domain must be a .og domain');
```

That check is gone. Any domain of any TLD that the user holds can now be the primary domain, and `primaryDomainId` is now a "domain key" rather than a token id. Both changes are explained in the update section at the end of this note.

Setting a new primary domain also resets the user's GM streak for that domain and clears any stale primary domain reference left behind if the domain changed owners, and opting in with a domain different from whatever domain a previous score was tied to purges that old score outright rather than letting it linger. The score itself is calculated immediately on opt in, wrapped in its own try catch so a scoring failure never rolls back a successful opt in, the user is told their score will simply be calculated on the next scheduled run instead.

## Six components add up to one number, capped at one thousand

`calculateTotalScore` in `ReputationService` runs six scoring calls in parallel and sums their results, each with its own maximum, `evmActivityScore` up to 250, `gmStreakScore` up to 200, `domainCountScore` up to 150, `domainTenureScore` up to 150, `nftActivityScore` up to 125, and `contractActivityScore` up to 125. Every normalizing formula lives in one pure, dependency free file, `scoring/score-normalizer.ts`, deliberately kept free of any database or API calls so the math itself is easy to test and reason about on its own.

The EVM activity score is the most involved. `EvmScoreService.calculate` queries Alchemy across five chains, Ethereum, Polygon, Arbitrum, BNB, and Base, for every wallet a user has connected, pulling transaction counts, first transaction date, ERC20 token count, and NFT count per chain, then combines those into one 0 to 1 score per wallet using fixed weights:

```ts
const WEIGHT_TX_COUNT = 0.40;
const WEIGHT_WALLET_AGE = 0.30;
const WEIGHT_ERC20 = 0.20;
const WEIGHT_NFT = 0.10;
```

When a user has more than one wallet, the scores are not simply averaged, the best wallet counts for seventy percent of the result and the average of the rest counts for the remaining thirty percent, so connecting a second, less active wallet can only ever help a score, never dilute it. Every one of the six calculators is defensive about failure independently, if a chain's data fetch fails, that chain is dropped and scoring continues on whatever chains succeeded, and if an entire component genuinely cannot be computed, the previous, already stored value for that component is preserved rather than the whole score collapsing to zero, each failure path is logged with a clear warning naming exactly which component fell back and why.

The GM streak score, domain count score, domain tenure score, and NFT and contract activity scores all reuse the loyalty mechanics covered elsewhere in this cluster, `GmScoreService` reads the exact same `GmStreakEntity` row described in the GM note, `DomainScoreService` counts a user's domains (only `.og` ones before October 2026, every TLD since) and separately measures how long the primary one has been held (falling back to a domain's own `createdDateTime` if a dedicated tenure record has not been populated yet), and the NFT and contract activity scores simply count how many of a user's own NFT collections and deployed contracts, from entirely separate feature components, have reached a `CONFIRMED` deployment status.

## The nightly cron, and the flag that freezes perk claims while it runs

`ReputationService.dailyCronRecalculate` runs at 3am every day and recalculates every user whose score is either older than the recalculation interval or who has been active in roughly the last week, in batches of one hundred, with a short delay between each user specifically to stay under Alchemy's rate limits, and up to three retries per user with exponential backoff before giving up on that one user for the run.

The part worth understanding closely is what happens around that batch, not inside it. Before the batch starts, a flag is set:

```ts
await this.systemFlagRepo.setCronRunning(true);
// ...batch runs...
await this.systemFlagRepo.setCronRunning(false); // in a finally block
```

That flag lives in its own tiny table, `tbl_system_flag`, and every perk claim attempt checks it first, refusing with a 503 if the cron is currently running. The comment explaining why is worth repeating directly, because it names a real fairness bug this code is specifically preventing, a user whose score gets recalculated early in the batch could otherwise claim a limited supply perk before a still queued user's score has even been touched yet, effectively cutting in line ahead of someone whose true, current score might have qualified them just as well. The flag also auto clears itself if it is ever left stuck for more than two hours, a defensive guard against the cron process crashing mid batch and leaving claims frozen indefinitely.

## The tier ladder, and what a user actually sees

Four tiers sit on top of the raw score, Bronze under 250, Silver from 250, Gold from 500, and Platinum from 750, and `getTier` is the one function every other read path calls to turn a number into a label consistently. `GET /reputation/score/me` returns the full breakdown per component along with its own max, the user's next tier and how many points away it is, how many wallets are connected out of a maximum of five slots, and a short list of plain language recommendations generated by comparing each component's score against its own maximum, "Check in daily to build your GM streak and earn more points" being the direct GM tie in. A score is also flagged `stale: true` in that response if it has not been recalculated in the last 48 hours, which is a real signal a frontend could use to explain why a number on screen looks out of date without the user having done anything wrong.

There is also a public side to all of this, `GET /reputation/score/:primaryDomainId` and `GET /reputation/leaderboard` both work without authentication, returning any opted in user's score by their domain, or a ranked list of everyone who has opted in, filterable by tier and by an all time or weekly window. Opting out is not a literal feature here, but the guard is effectively the same one that gates every other route, once `isReputationOptedIn` is false a lookup for that user's score returns 404 instead of leaking a stale number.

## Update from the late October 2026 uat pull

This section covers `dc1ba3e8` to `9fafee5f` (22 October 2026). The relevant commits are `764cf04e` (8 October, "Implemented the namehas functionality and replaced removed the og doamin gard form the complete system...") and `9a2b2530` (13 October, "Fixed the bugs"). The six part formula, the caps, the tiers, the cron and the perk freeze flag are all unchanged. Three things did change: who can opt in, what `primaryDomainId` means, and how the leaderboard finds domain names.

### Anyone with a domain can opt in now

`POST /reputation/opt-in`, `GET /reputation/score/me` and `GET /reputation/score/me/history` swapped `OgDomainGuard` for `DomainHolderGuard`, which asks "does this user own at least one non deleted domain row, of any TLD" instead of "at least one `.og`". The guard is shown in the [GM note's update section](04-gm-daily-checkin-and-streaks.md). The TLD check in `primaryDomainSet` was deleted outright, along with the now unused `splitDomainNameAndTLD` import, and the Swagger text was updated to "Must be a domain owned by the user, of any TLD." `DomainScoreService.calculateCount` now calls `countDomainsByUser` instead of `countOgDomainsByUser`, so the domain count score (still capped at 150) counts every domain you hold, not just `.og` ones. The recommendations text followed suit, "Acquire additional domains" and "Hold your domains longer" instead of ".og domains". A test in `reputation.service.any-domain.spec.ts` checks that no recommendation mentions `.og` any more.

### primaryDomainId is now a domain key, not a token id

This is the part a frontend developer is most likely to trip over. Before this pull, `primaryDomainId` (on `tbl_user`, on `tbl_reputation_score`, in GM, perks and builder profile) held the `token_id` of the domain NFT. Now it holds a domain key, made by one function:

```ts
// src/@core/utils/domain-key.util.ts
export const DOMAIN_KEY_PATTERN = /^[0-9]{1,78}$/;

export function computeDomainKey(domainName: string | null | undefined): string | null {
    ...
    if (trimmed.split('.')[0].toLowerCase() === 'undefined') return null;
    if (!trimmed.includes('.')) return null;
    try {
        return BigInt(namehash(trimmed)).toString(10);
    } catch {
        return null;
    }
}
```

`namehash` is the EIP 137 algorithm ENS uses to turn `alice.eth` into a single 256 bit number. The doc comment above the function gives the reason for the switch: Unstoppable Domains token ids already are this same value, so for `.og` "the key equals token_id", but ENS `.eth`, SPACE ID `.bnb` and `.arb` mint token ids from the label alone, so `alice.eth`, `alice.bnb` and `alice.arb` would all share one `token_id`. While only `.og` was allowed that never mattered. The moment any TLD was allowed, a token id could point at three different people's domains, so a collision safe key was needed. A side effect worth knowing: because every primary domain before this change was a `.og`, and for `.og` the key and the token id are the same number, existing `primaryDomainId` values should have stayed valid without a data migration. I am taking that from the code comment; I did not check real data.

The key is stored in a new nullable, indexed `domain_key` column on `tbl_domain_detail_bc` (and on `tbl_domain_tenure`), written by the domain detail repository's bulk methods, with a one time backfill script at `src/scripts/backfill-domain-keys.ts` for older rows. Those files belong to the domain cluster; what matters here is that the reputation code now looks domains up with `findByDomainKeyAndUserId` everywhere it used `findByTokenIdAndUserId`, and that the API validates the shape. `SetPrimaryDomainDto` now reads:

```ts
// src/components/reputation-gm-perk/reputation/dtos/set-primary-domain.dto.ts
@ApiProperty({ description: 'Domain key of the domain to set as primary (the domain_key returned by the domains list, a decimal string). The user must own the domain.' })
@IsNotEmpty()
@Matches(DOMAIN_KEY_PATTERN, { message: DOMAIN_KEY_MESSAGE })
primaryDomainId: string;
```

and the public `GET /reputation/score/:primaryDomainId` route runs its path parameter through `ParseDomainKeyPipe` (`src/@core/validation-pipes/domain-key.pipe.ts`), which returns a 400 for anything that is not 1 to 78 digits. The old Swagger text said "UUID of the .og domain", which was already wrong before this change (it was a token id); now the description matches the code. In practice, the frontend should send the `domain_key` field it gets from the domains list.

### Rows that do not have a key yet heal themselves

Rows synced before `domain_key` existed have it as `null` until the backfill reaches them. If reputation simply looked up by key, such a user would look like they no longer owned their primary domain, and `calculateTotalScore` would purge their score and clear their `primaryDomainId` (that purge branch is still there, at around line 484). So `ReputationService` gained a private helper, and every place that used to call `findByTokenIdAndUserId` (`primaryDomainSet`, `getPrimaryDomain`, `getOptInStatus`, `optIn`, `calculateTotalScore`, and `buildScoreResponse`, which builds the `score/me` payload) now calls it instead:

```ts
// src/components/reputation-gm-perk/reputation/services/reputation.service.ts (line 69)
private async findOrFillDomainKey(userId: string, domainKey: string) {
    const found = await this.domainBcRepo.findByDomainKeyAndUserId(domainKey, userId);
    if (found) return found;

    const unkeyed = await this.domainBcRepo.findUnkeyedByUserId(userId);
    const match = unkeyed.find((row) => computeDomainKey(row.domainName) === domainKey);
    if (!match) return null;

    await this.domainBcRepo.setDomainKey(match.id, domainKey);
    ...
    return match;
}
```

The security reasoning is in the comment above it, and it is a nice pattern to learn: the key the client sent is never trusted on its own. The server only looks at the caller's own unkeyed rows, recomputes the key from each stored name, and accepts the client's key only if one of those recomputed keys matches. `setDomainKey` also only writes where `domain_key IS NULL`, so it can never overwrite a key that is already set. `reputation.service.any-domain.spec.ts` (157 lines, added across `764cf04e` and `9a2b2530`) tests exactly this: a key that none of the unkeyed rows hash to is rejected and nothing is saved, the server "never accepts a key the client made up for a name the user does not hold", and an unkeyed row no longer triggers the purge.

One thing to keep in mind: this healing only lives in `ReputationService`. `DomainScoreService.calculateTenure`, the domain name lookup inside `GmService.checkin`, and the builder profile service all call `findByDomainKeyAndUserId` directly, so for a row that has not been keyed yet they behave as if the domain is not there (the tenure score falls back to 0, for example) until something else fills the key in, such as the user setting the same primary domain again or the backfill script being run.

### The leaderboard looks names up by key

`ReputationScoreRepository` used to fetch display names for a page of scores with `WHERE d.token_id IN (...)` and `MIN(d.domainName)`. With shared token ids, `MIN` would have picked an arbitrary one of `alice.arb`, `alice.bnb` and `alice.eth`. Both the public leaderboard and the admin leaderboard now call one new private method, `resolveDomainNames` (line 30), which selects by `domain_key`, skips soft deleted rows, and prefers the row that belongs to the score's own user, falling back to any other live row with that key (a transfer that has not synced yet). The admin leaderboard search subquery was changed the same way, to `SELECT d.domain_key ... WHERE d."isDeleted" = false AND LOWER(d."domainName") LIKE ...`. If no name is found at all, the response still falls back to `domainMap.get(score.primaryDomainId) ?? score.primaryDomainId` (lines 153 and 282), which means a frontend can receive a 70 odd digit number as `domainName`. That was true before too, but the number is now a key rather than a token id.

`upsertScore` also gained a warning. A score row is unique per `primaryDomainId`, and a key is one per name, so the only way a write for user B can hit a row owned by user A is that the name changed hands. The code keeps its old behaviour (the row is updated in place and moves to the new user) but now logs `Score row for domain key ... moves from user A to user B` so it is visible. The new `reputation-score.repository.domain-key.spec.ts` (126 lines) covers the name resolution, the search, and this warning, and `scoring/domain-score.service.spec.ts` (68 lines) covers the key based tenure lookups and the count call.
