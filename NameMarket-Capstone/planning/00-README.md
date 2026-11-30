# NameMarket Planning Folder

NameMarket is a small domain name marketplace you build yourself, backend and frontend, to become a fullstack developer on the same stack Endless Domains runs. Sellers link a wallet, list names they own by signing an order, buyers pay, the backend settles the sale, and everyone sees their activity history. It is deliberately a smaller version of the product you already work on every day, so the business never needs explaining and every ounce of attention goes into the engineering.

Nothing in this folder is code. This is the plan you return to at the start of every phase.

## Why this project and not another tutorial

Your other folders are good at teaching one idea at a time. The Endless backend notes taught you how a large real system is put together. What neither gave you is the experience of writing a backend yourself, from an empty folder to something deployed, where every decision and every bug is yours. That is the gap this project closes.

Three choices make it worth the time:

1. **Same stack as Endless.** NestJS, PostgreSQL, TypeORM 0.3 with real migrations, class-validator, JWT, ethers v6, Jest, Docker, and AWS (ECS, RDS, Secrets Manager, CloudWatch) with Terraform. Everything you learn transfers directly to work. No MongoDB, Prisma or GraphQL here; they are good tools, Endless just doesn't use them.
2. **A reference answer for every phase.** Each phase links the Endless backend notes and source files that solve the same problem. Build your version first, then compare. The comparison is where most of the learning happens.
3. **You write the code.** AI reviews it, explains errors and answers questions. It does not write phases for you. See [15-working-with-ai-as-a-reviewer.md](15-working-with-ai-as-a-reviewer.md).

## How to read this folder

Read it in order once, then use each phase file as your brief for that phase.

1. [01-PRD-master.md](01-PRD-master.md), the product: who uses it, every feature, what is out of scope.
2. [02-tech-stack-and-architecture.md](02-tech-stack-and-architecture.md), the stack, folder layout, conventions, and the frontend track.
3. [03-data-model.md](03-data-model.md), every table, column and relationship, and why each one exists.
4. The ten phases, each a small PRD with goal, scope, acceptance criteria, tests, and an Endless comparison:
   1. [04-phase-1-foundations-and-config.md](04-phase-1-foundations-and-config.md)
   2. [05-phase-2-accounts-and-auth.md](05-phase-2-accounts-and-auth.md)
   3. [06-phase-3-wallet-proof.md](06-phase-3-wallet-proof.md)
   4. [07-phase-4-domains-browsing-and-pagination.md](07-phase-4-domains-browsing-and-pagination.md)
   5. [08-phase-5-listings-as-signed-orders.md](08-phase-5-listings-as-signed-orders.md)
   6. [09-phase-6-history-and-summary.md](09-phase-6-history-and-summary.md)
   7. [10-phase-7-the-chain-poller.md](10-phase-7-the-chain-poller.md)
   8. [11-phase-8-payments-webhooks-and-settlement.md](11-phase-8-payments-webhooks-and-settlement.md)
   9. [12-phase-9-files-email-and-hardening.md](12-phase-9-files-email-and-hardening.md)
   10. [13-phase-10-deploying-to-aws.md](13-phase-10-deploying-to-aws.md)
5. [14-roadmap-and-milestones.md](14-roadmap-and-milestones.md), pace, what done looks like after each phase, and the compare ritual.
6. [15-working-with-ai-as-a-reviewer.md](15-working-with-ai-as-a-reviewer.md), how to use AI without letting it do the learning for you.

## Where the references live

1. Endless backend source (read only): `D:\Akshat Endless\backend\backend`
2. Your notes on it: `NEST JS\Endless-Domains-Backend-Notes`, especially clusters 01, 02, 09, 10 and 12, and the findings in note 07.
3. The real History API contract you already have: Guru's Postman collection "MPV2 History, Summary, Date Range, Multi Type" (27 Oct 2026). Phase 6 turns it into your test list.

## The one rule

Every phase ends with three things: it works, its tests pass, and you can explain every line you committed without looking anything up. If the third one isn't true, the phase isn't done.

Written 27 Oct 2026.
