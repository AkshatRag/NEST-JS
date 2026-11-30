# Roadmap and Milestones

## Pace

Part time (evenings plus one weekend day), roughly 3 to 4 months. Being slow on phases 1, 5 and 7 is normal; they carry the most new ideas.

| Phase | Rough time | Hardest new idea |
|---|---|---|
| 1 Foundations | 1 week | Migrations and config validation |
| 2 Accounts and auth | 1 to 2 weeks | Refresh rotation and reuse detection |
| 3 Wallet proof | 1 week | Single use nonces under concurrency |
| 4 Domains and pagination | 1 to 2 weeks | Cursor pagination with tie breakers |
| 5 Listings | 2 weeks | Typed signatures and a state machine |
| 6 History | 1 week | Merged sources, dates in UTC |
| 7 Chain poller | 2 weeks | Exactly once processing with two copies |
| 8 Payments | 1 to 2 weeks | Two outside signals, one state machine |
| 9 Files, email, hardening | 1 week | The outbox |
| 10 AWS | 2 weeks | Networking and IAM |

The frontend for each phase runs alongside, a few evenings per phase.

## What done looks like after each phase

1. **Phase 1**: the app refuses to boot with a bad key, migrations run and revert, CI is green, `/health` answers.
2. **Phase 2**: sign up, log in, refresh, and a replayed refresh token locks out the session family.
3. **Phase 3**: a wallet is linked with a signature, and wallet routes refuse a proof older than an hour.
4. **Phase 4**: 30 real names from Amoy, a browse feed that never repeats or skips a row, a watchlist.
5. **Phase 5**: names listed by signature, every rejection code proven, expiry automatic.
6. **Phase 6**: every case from Guru's Postman collection passes against your API.
7. **Phase 7**: transfers in MetaMask show up on their own, and two pollers never double apply.
8. **Phase 8**: a card payment plus an on chain transfer completes a sale with correct amounts, and replayed webhooks do nothing.
9. **Phase 9**: avatars go straight to S3, no email is ever lost, login is rate limited.
10. **Phase 10**: a push to main deploys to AWS, and `terraform destroy` cleans it all up.

## The compare ritual (end of every phase)

1. Open the matching Endless notes and code listed in the phase file.
2. Write three things Endless does better and one thing yours does better, in `planning/journal/phase-N.md`.
3. Write one question you can't answer yet. Answer it before starting the next phase, or carry it forward on purpose.

The journal is the record of your progress, and it's what you'll talk through in interviews or with your senior when you ask for backend work.

## Your own notes, not generated ones

At the end of phases 4, 7 and 10, pick one Endless feature folder you haven't had summarised for you and write its note yourself, in your own words, before reading any AI summary. Then compare. This is the test from your roadmap note 08, and the clearest sign your understanding is your own.

## Habits that matter more than speed

1. Write the failing test before the code, starting with the failure cases.
2. Commit small, with messages that say why.
3. Read every migration before running it.
4. When stuck for more than an hour, write the question down precisely before asking anyone, AI included. Half the time writing it answers it.
5. Keep using the work habit you already have: write the API contract (DTO, route, errors) before the implementation.
