# Phase 7: The Chain Poller

## Goal

A background worker that reads `Transfer` events from your contract and keeps the database true to the chain: owners stay current, and listings whose name moved elsewhere become invalidated. It must survive restarts, RPC failures and a second copy of itself running at the same time.

## What you'll learn

Reading logs with ethers (`getLogs`, topics, decoding), confirmations and reorgs, cursors and checkpoints, idempotency, Postgres advisory locks, error classification and retries. This is the phase that teaches the most real backend thinking.

## Endless reference

1. Notes: cluster 12 `08-the-onchain-event-poller-architecture.md`, `09-applying-seaport-and-domain-events.md`; cluster 05 `09-listener-what-it-really-is.md` (the old design, and why it wasn't really a listener).
2. Code: `src/components/marketplacev2/poller/`.

## Scope

1. **Loop.** Every 10 seconds (a `setInterval` or `@Interval`, never overlapping itself): read `head = latest block − CONFIRMATIONS` (start with 5), read `from = chain_cursor.last_block + 1`, fetch logs in chunks of at most 1,000 blocks, process, advance the cursor.
2. **One transaction per chunk.** Apply every event and move the cursor in the same database transaction, so a crash in the middle means the chunk is redone, never half applied.
3. **Idempotent apply.** Insert each log into `chain_events` with `ON CONFLICT (tx_hash, log_index) DO NOTHING`; only apply events that were actually inserted. Running the same chunk twice changes nothing.
4. **What a `Transfer` does.** Update `domains.owner_address`. If the domain has an `active` order and the new owner isn't the seller, transition it to `invalidated` (through phase 5's `transition`). If it has a `paid` order and the new owner is the buyer's wallet, that completes a sale (phase 8 wires the rest).
5. **Two copies.** Take `pg_try_advisory_xact_lock(<key>)` at the start of each chunk's transaction; a copy that doesn't get the lock skips this tick. Then actually start two copies of the app and watch the logs.
6. **Errors.** Classify RPC errors as retryable (timeouts, rate limits: back off and retry) or fatal (bad config: log loudly and stop the loop). Never advance the cursor past a chunk that failed.
7. **Boot check.** On start, confirm the contract address has code and the `Transfer` topic matches, and refuse to run otherwise (Endless asserts its topics at boot).
8. **Admin view.** `GET /admin/chain/status`: last block, head, lag, last error, last success time.

## Acceptance criteria

1. Transferring a name in MetaMask updates its owner in the API within a minute.
2. Transferring a listed name invalidates its listing and removes it from the feed.
3. Killing the app mid chunk and restarting loses nothing and applies nothing twice.
4. Two copies running together never apply an event twice (check `chain_events` count and logs).
5. Unplugging the network makes the loop back off and recover without moving the cursor wrongly.

## Tests to write

1. Unit: chunking math, error classification, the apply logic per event with an in memory fake.
2. Integration: run the poller against a local Anvil chain (Foundry) or a mocked provider: replay, restart in the middle, two pollers with the lock against the real test database.

## Compare with Endless

Note 08 has an honest section on several processes and reorgs. Compare its answer with yours. Then read the finding about `setInterval` loops in Endless and whether they'd double run on two ECS tasks; you'll understand it properly now.

## Stretch

Handle a reorg deeper than your confirmations: store block hashes in the cursor and rewind when the parent hash doesn't match.
