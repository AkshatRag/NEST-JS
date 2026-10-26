# 09. Domain Keys, a Namehash Identity for Every Domain

## Why this note exists

Added in the late October 2026 update. Commit `764cf04e` (8 October 2026, "Implemented the namehas functionality and replaced removed the og doamin gard...") gave every row in `tbl_domain_detail_bc` and `tbl_domain_tenure` a new column, `domain_key`, and moved every "which domain does the user mean" lookup in the app from `token_id` to that key. It came with a shared utility, a validation pipe, a backfill script and a verification script, and commit `9a2b2530` (13 October) tightened the utility. The same commit removed the `.og` only `OgDomainGuard` and replaced it with `DomainHolderGuard`, which lets anyone holding any domain into reputation, GM, perks, builder profile, NFT collections and contract deployment. Those features are covered in clusters 02, 05 and 08. This note is about the identity itself.

## The problem with `token_id`

Note 01 already showed that a token id is only unique inside its own NFT contract. It is worse than that across providers here. The code comment on the new utility says it directly:

```ts
// src/@core/utils/domain-key.util.ts (lines 24 to 34)
/**
 * Collision safe identity for a domain: the EIP 137 namehash of the full, normalised name,
 * as a decimal string.
 *
 * Unstoppable Domains token IDs are this same value, so for .og the key equals token_id.
 * ENS .eth, SPACE ID .bnb and .arb mint token IDs from the label alone, so alice.eth,
 * alice.bnb and alice.arb share a token_id but get three different keys here.
 ...
 */
```

ENS and the SPACE ID style registrars compute a token id as `keccak256("alice")`, the hash of the label without the TLD. So `alice.eth`, `alice.bnb` and `alice.arb` really do have the same token id. As long as only `.og` holders could use the reputation features, that did not matter. Once any TLD was allowed in, `primaryDomainId` (which used to hold a token id) could no longer say which domain a user meant.

## What namehash is

Namehash is the algorithm from EIP 137 that ENS uses to turn a full name into one 32 byte node. You split the name on dots, hash each label, and fold the hashes together from the right, so `alice.eth` and `alice.bnb` end in different values because the TLD label is part of the input. A subdomain also gets a different value from its parent. If you remember the `node` column from note 01, that is the same idea. ethers v6 exposes it as `namehash`, and applies ENSIP 15 normalisation first (lowercasing and Unicode rules), throwing on names it considers invalid.

The key is that hash written as a decimal string, which is why the format rule is "1 to 78 digits": the largest 256 bit number has 78 decimal digits.

```ts
// src/@core/utils/domain-key.util.ts (lines 3 to 5 and 35 to 56)
export const DOMAIN_KEY_PATTERN = /^[0-9]{1,78}$/;
export const DOMAIN_KEY_MESSAGE = 'primaryDomainId must be a domain key (decimal digits only, up to 78 characters)';

export function computeDomainKey(domainName: string | null | undefined): string | null {
    if (typeof domainName !== 'string') return null;
    const trimmed = domainName.trim();
    if (!trimmed) return null;
    // The arbitrum and BNB producers build names with a template, so missing metadata gives
    // "undefined.arb" / "undefined.bnb". Every such row would share one key, so they get none.
    if (trimmed.split('.')[0].toLowerCase() === 'undefined') return null;
    // A name with no dot is not a domain. The UD sync stores the bare token id as the name when
    // metadata fails, and hashing that would give a key that matches nothing.
    if (!trimmed.includes('.')) return null;
    try {
        return BigInt(namehash(trimmed)).toString(10);
    } catch {
        return null;
    }
}
```

Two things are worth learning from this function. First, it never throws, it returns `null` for anything it cannot key, so a sync of a hundred domains never fails because of one strange name. Second, the two guard clauses added in `9a2b2530` document real dirty data the sync already produces: rows literally named `undefined.arb` or `undefined.bnb` when Alchemy metadata is missing, and UD rows whose "name" is just a token id. Those rows are kept, just without a key.

Why decimal and not hex? Because Unstoppable Domains token ids are already the namehash in decimal. So for every `.og` domain (a UD TLD), the new key is exactly the old `token_id`. My reading is that this was chosen on purpose: every existing `primaryDomainId` value was set under the old `.og` only rule, so every stored value was already a valid domain key and no user data had to be migrated. The scripts below check exactly that assumption.

## How it is stored

Two entity changes, and no migration file, because this team's `run/deploy.sh` generates and runs a fresh migration from the entities on every deploy (root note 04 explains that workflow and its risks).

```ts
// src/components/domain/domain-detail/entity/domain-detail_bc.entity.ts
@Index('idx_domain_detail_bc_domain_key', ['domain_key'])
@Index('idx_domain_detail_bc_user_id_domain_key', ['userId', 'domain_key'])
...
// Unlike token_id it is unique per name across providers. Written by the repository bulk
// methods, null only when the name cannot be normalised.
@Column({ nullable: true })
domain_key: string;
```

`tbl_domain_tenure` gets the same nullable column plus `idx_domain_tenure_domain_key`. Neither column is `unique`, and the existing unique constraints (`domainName, token_id, userId` and `domainName, domainProvider, userId`) did not change, because the same name can legitimately sit in two users' rows while a transfer has not been synced yet.

The key is never accepted from a caller when writing. `DomainDetailBCRepo` runs every insert through one private helper, `withKeys` (line 120), which calls `withDomainKeys` from the utility. That helper overwrites any `domain_key` already on the object and logs the unkeyable names once:

```ts
// src/components/domain/domain-detail/domain-detail-bc.repo.ts (lines 118 to 128)
// Every write to tbl_domain_detail_bc goes through the two bulk methods below, so domain_key is
// set here and nowhere else: login, refresh and the listing sync action all land in them.
private withKeys(data: DomainDetailBCEntity[], context: string): DomainDetailBCEntity[] {
    const { rows, unkeyableNames } = withDomainKeys(data);
    if (unkeyableNames.length > 0) {
        new Logger(DomainDetailBCRepo.name + '-' + context).warn(
            `${unkeyableNames.length} domain(s) saved without a domain_key: ${unkeyableNames.slice(0, 5).join(', ')}`,
        );
    }
    return rows as DomainDetailBCEntity[];
}
```

The tenure repository does the same through `computeDomainKey` in `upsertTenureRecords`, with one extra step explained in note 07's update.

## How it is read

The old `findByTokenIdAndUserId` methods on both repositories were replaced by `findByDomainKeyAndUserId`. The domain detail version ignores soft deleted rows and picks the newest row if there are several:

```ts
// src/components/domain/domain-detail/domain-detail-bc.repo.ts (lines 510 to 516)
async findByDomainKeyAndUserId(domainKey: string, userId: string): Promise<DomainDetailBCEntity | null> {
    if (!domainKey) return null;
    return this.repo.findOne({
        where: { domain_key: domainKey, userId, isDeleted: false },
        order: { createdDateTime: 'DESC' },
    });
}
```

Its callers are the builder profile, GM, reputation and domain score services. The repo also gained `findUnkeyedByUserId`, `setDomainKey` (which only writes if the column is still `NULL`) and `countDomainsByUser`, which replaced `countOgDomainsByUser` by simply dropping the `LIKE '%.og'` filter. `DomainHolderGuard` calls that count.

On the way in, any `primaryDomainId` from a client is checked for format before it reaches a service. Body DTOs (`PrepareContractDto`, `PrepareCollectionDto`, the reputation set primary DTO) use `@Matches(DOMAIN_KEY_PATTERN, { message: DOMAIN_KEY_MESSAGE })`, and route or query parameters use a new pipe:

```ts
// src/@core/validation-pipes/domain-key.pipe.ts (whole class)
@Injectable()
export class ParseDomainKeyPipe implements PipeTransform<string, string> {
    transform(value: string): string {
        if (typeof value !== 'string' || !DOMAIN_KEY_PATTERN.test(value)) {
            throw new BadRequestException(DOMAIN_KEY_MESSAGE);
        }
        return value;
    }
}
```

That is used as `@Query('primaryDomainId', ParseDomainKeyPipe)` in the GM controller and `@Param('primaryDomainId', ParseDomainKeyPipe)` in the public reputation score route. If you have only used `ParseUUIDPipe` or `ParseIntPipe`, this is the same idea written by hand: a tiny class that validates and passes the value through, or throws a 400.

Format is not ownership. A user can send any 78 digit number. Ownership is proved later by `findByDomainKeyAndUserId(key, userId)` finding the caller's own row.

## Backfilling the rows that existed before the column

Rows synced before the deploy have `domain_key = NULL`, so `src/scripts/backfill-domain-keys.ts` exists to fill them. Its header says to run it with `npx ts-node -r tsconfig-paths/register src/scripts/backfill-domain-keys.ts [--apply] [--batch=1000]` with `POSTGRES_*` variables set, and that it is a dry run unless you pass `--apply`. It talks to Postgres directly with the `pg` client, not through Nest or TypeORM, and for each of the two tables it walks the primary key in batches:

```ts
// src/scripts/backfill-domain-keys.ts (lines 26 to 32 and 50 to 56)
SELECT id, "domainName" FROM ${table}
 WHERE domain_key IS NULL AND id > $1::uuid
 ORDER BY id
 LIMIT $2
...
UPDATE ${table} AS t
 SET domain_key = v.domain_key
 FROM unnest($1::uuid[], $2::text[]) AS v(id, domain_key)
 WHERE t.id = v.id AND t.domain_key IS NULL
```

Three patterns here are worth copying in your own scripts. Keyset pagination (`id > lastId ORDER BY id`) instead of `OFFSET`, so rows that stay `NULL` because they cannot be keyed are not scanned again on the next batch. A bulk update from two parallel arrays with `unnest`, so one round trip updates a thousand rows. And `AND t.domain_key IS NULL` in the update, which makes the script safe to run twice and safe to run while the app is writing keys itself. It finishes with a sanity check, counting `.og` rows where `domain_key <> token_id`, expected `0`.

Nothing runs this automatically. `run/deploy.sh` does not call it, so someone has to run it by hand once per environment. Until they do, an older row only gets a key when the user next refreshes their domains (the refresh deletes and reinserts every row, through `withKeys`), or when the reputation service's `findOrFillDomainKey` (`src/components/reputation-gm-perk/reputation/services/reputation.service.ts` lines 69 to 81) finds the user's unkeyed row whose name hashes to the requested key and calls `setDomainKey` on it. That lazy fill only happens on the "set primary domain" path; the builder profile and GM lookups call `findByDomainKeyAndUserId` directly and would simply miss an unkeyed row. The backfill header also mentions a SQL file under `docs/B10_ANY_DOMAIN_REPUTATION/`, but no `docs` folder exists in the repository at `9fafee5f`, so I could not read it.

## Verifying the idea before trusting it

`src/scripts/verify-domain-keys.ts` is the "Sprint 1" script that was written to test the whole hypothesis against real data before any code relied on it. It runs inside `BEGIN TRANSACTION READ ONLY` and always rolls back, and its comment says to point it at a read replica or a restored copy. It reports four things: whether every `.og` row's `token_id` equals `computeDomainKey(domainName)`, which token id formats each provider stores (decimal, `0x` hex, other, null), which token ids are shared by more than one distinct name (the ENS and SPACE ID collision above), and which full names appear under more than one provider. It also counts computed key collisions between different names, then prints `VERDICT: PASS` only if there are no `.og` mismatches and no key collisions.

This is a good habit to take into your own work: when a change depends on an assumption about production data, write a read only script that proves the assumption first.

## Tests

`src/@core/utils/domain-key.util.spec.ts` checks the EIP 137 test vectors, case and whitespace insensitivity, that `alice.eth`, `alice.bnb` and `alice.arb` get three different keys, the placeholder name rules, and that `withDomainKeys` overwrites a caller's key without mutating its input. There are also `domain-key.pipe.spec.ts`, `domain-detail-bc.repo.domain-key.spec.ts`, `domain-tenure.repo.domain-key.spec.ts` and `user.repo.domain-key.spec.ts`.

## For the frontend

Anything that used to send a token id as `primaryDomainId` must now send the domain key, a decimal string. For `.og` names the value is the same as before. For anything else, use the `domain_key` the domains list now returns on each row (the Swagger text on `SetPrimaryDomainDto` says exactly that), or compute it with `namehash` from ethers (or viem) on the full name and convert the hex to decimal. Do not send it as a JavaScript number: 78 digits is far beyond `Number.MAX_SAFE_INTEGER`, so keep it a string end to end.
