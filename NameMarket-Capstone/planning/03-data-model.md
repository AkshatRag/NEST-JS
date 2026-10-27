# Data Model

Every table is created by a migration you write or generate and then read before running. Columns are snake_case in the database, camelCase in entities. All ids are `uuid` unless noted. All times are `timestamptz`.

## Tables by phase

### Phase 2: accounts

**users**
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | |
| email | citext unique | lowercase unique without extra code |
| password_hash | text | bcrypt |
| username | citext unique null | set after sign up, checked live |
| display_name | text null | |
| avatar_key | text null | S3 key, phase 9 |
| role | enum `user`, `admin` | default `user` |
| email_verified_at | timestamptz null | phase 9 |
| created_at, updated_at | timestamptz | |
| deleted_at | timestamptz null | soft delete |

**refresh_tokens**
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | also the `jti` inside the token |
| user_id | uuid fk users | index |
| family_id | uuid | every rotation keeps the family; reuse revokes the family |
| token_hash | text | argon2 of the token, never the token itself |
| expires_at | timestamptz | |
| revoked_at | timestamptz null | |
| replaced_by | uuid null | the token it was rotated into |
| user_agent, ip | text null | for "log out everywhere" lists |

### Phase 3: wallets

**wallets**
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | |
| user_id | uuid fk users | unique: one EVM wallet per user |
| address | text unique | lowercase, one user per wallet |
| verified_at | timestamptz | |
| created_at | timestamptz | |

**wallet_nonces**
| Column | Type | Notes |
|---|---|---|
| nonce | text pk | random 32 bytes hex |
| user_id | uuid fk users | |
| expires_at | timestamptz | 5 minutes |
| used_at | timestamptz null | single use, set with a conditional UPDATE |

### Phase 4: domains and watchlist

**domains**
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | |
| contract_address | text | lowercase |
| token_id | numeric(78,0) | uint256 |
| name | text | `alice` |
| tld | text | `nm` |
| owner_address | text | lowercase, kept current by the poller (phase 7) |
| created_at, updated_at | timestamptz | |
| | | unique (contract_address, token_id); index (owner_address); index (tld) |

**watchlist** (many to many with its own data)
| Column | Type | Notes |
|---|---|---|
| user_id | uuid fk users | composite pk with domain_id |
| domain_id | uuid fk domains | |
| created_at | timestamptz | |

### Phase 5: orders and listing events

**orders**
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | |
| order_hash | text unique | EIP712 hash, the public id |
| domain_id | uuid fk domains | |
| seller_address | text | lowercase |
| price_usdt | numeric(78,0) | minor units |
| fee_bps | int | 250 |
| start_time, end_time | timestamptz | |
| salt | text | |
| signature | text | |
| status | enum `active`, `cancelled`, `expired`, `invalidated`, `paid`, `filled`, `refund_due`, `refunded` | |
| buyer_user_id | uuid null | set when paid (phase 8) |
| paid_at, filled_at, cancelled_at | timestamptz null | |
| created_at, updated_at | timestamptz | |
| | | **partial unique index**: one row per domain_id `WHERE status IN ('active','paid')` |

**listing_events** (append only)
| Column | Type | Notes |
|---|---|---|
| id | bigserial pk | ordering tie breaker |
| order_id | uuid fk orders | |
| domain_id | uuid fk domains | |
| user_id | uuid null | who caused it, null for the poller |
| type | enum `listed`, `cancelled`, `expired`, `invalidated`, `paid`, `filled`, `refund_due`, `refunded` | |
| occurred_at | timestamptz | index with id |

### Phase 7: chain sync

**chain_cursor** (one row per chain and contract)
| Column | Type | Notes |
|---|---|---|
| key | text pk | e.g. `amoy:0xabc…` |
| last_block | bigint | last fully processed block |
| updated_at | timestamptz | |

**chain_events** (idempotency and audit)
| Column | Type | Notes |
|---|---|---|
| id | bigserial pk | |
| tx_hash | text | |
| log_index | int | unique (tx_hash, log_index) |
| block_number | bigint | |
| event | text | `Transfer` |
| payload | jsonb | decoded args |
| processed_at | timestamptz | |

### Phase 6 creates it, phase 8 fills it: sales

`transactions` is created in phase 6 so the History API has buys and sells to merge (tests insert rows directly). Real rows start arriving in phase 8.

**transactions** (completed sales)
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | |
| order_id | uuid fk orders unique | one sale per order |
| buyer_user_id, seller_user_id | uuid | |
| buyer_address, seller_address | text | |
| price_usdt, fee_usdt, seller_usdt | numeric(78,0) | fee rounded down, seller = price − fee |
| transfer_tx_hash | text | the on chain transfer that completed it |
| occurred_at | timestamptz | |

### Phase 8: payments

**webhook_events**
| Column | Type | Notes |
|---|---|---|
| id | bigserial pk | |
| provider | text | `stripe` |
| event_id | text | unique (provider, event_id): Stripe retries must do nothing twice |
| type | text | |
| payload | jsonb | |
| received_at, processed_at | timestamptz | |

### Phase 9: email

**outbox**
| Column | Type | Notes |
|---|---|---|
| id | bigserial pk | |
| kind | text | `verify_email`, `name_sold`, `transfer_reminder` |
| to_user_id | uuid fk users | |
| payload | jsonb | template data |
| send_after | timestamptz | lets reminders wait 24 hours |
| sent_at | timestamptz null | |
| attempts | int | |
| last_error | text null | |

**email_tokens**
| Column | Type | Notes |
|---|---|---|
| id | uuid pk | |
| user_id | uuid fk users | |
| token_hash | text | sha256 of the emailed token |
| expires_at, used_at | timestamptz | single use, 24 hours |

## Relationship shapes to notice

1. **One to one**: user and wallet (enforced by a unique `user_id`).
2. **One to many**: domain and orders; order and listing events.
3. **Many to many with data**: users and domains through watchlist.
4. **State machine on a row**: `orders.status`. Write the allowed transitions down in phase 5 and enforce them in one place (a `transition(order, to)` function), never with scattered `status =` assignments.

## Compare with Endless

Open `src/components/marketplacev2/order/entity` and the history and transaction entities, plus note 03 and note 07 in cluster 12. Write down where Endless keeps state you put in one table (it splits listing status, listing history and transactions into separate tables), and which design you'd pick for a team of ten instead of one.
