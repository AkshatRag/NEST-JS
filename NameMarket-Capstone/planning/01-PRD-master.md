# NameMarket: Master PRD

## The product in one paragraph

NameMarket lets people who own domain name NFTs on Polygon list them for sale and lets anyone buy them. A seller signs a listing in their wallet (free, no gas), the backend checks and stores that signed order, a buyer pays, and the sale completes once the name actually moves to the buyer on chain. Every user has an activity history with a summary of what they spent and earned. It is a teaching sized copy of Endless Domains marketplace v2, built by one person.

## Users

1. **Visitor**: not signed in. Browses listed names, opens a name's page.
2. **User**: signed in with email and password. Has a profile, a watchlist, a history.
3. **Seller**: a user with a verified wallet that owns names. Lists, cancels, sees their sales.
4. **Buyer**: a user who pays for a listed name and receives it.
5. **Admin**: sees platform stats, can hide a listing, can mark a refund done.

## Features

### Accounts (phase 2)
1. Sign up and log in with email and password.
2. Access token (15 minutes) and refresh token (30 days) with rotation: every refresh issues a new refresh token and revokes the old one. Reusing a revoked refresh token revokes the whole family.
3. Log out (revokes the refresh token), log out everywhere.
4. Profile: username (unique, checked live), display name, avatar (phase 9).
5. Roles: user and admin.

### Wallets (phase 3)
1. Link one EVM wallet by signing a one time message (nonce).
2. Wallet proof inside the access token: `walletAddress` and `walletVerifiedAt` claims.
3. Routes that act for a wallet require a proof from the last hour.

### Domains and browsing (phase 4)
1. Names come from a test ERC721 contract you deploy on Polygon Amoy (testnet). Each token is a name like `alice.nm`.
2. Browse listed names with filters (TLD, price range, search) and sorts (newest, price low to high, high to low).
3. Offset pagination first, then cursor pagination for the browse feed.
4. Name page: owner, current listing, recent activity.
5. Watchlist: add, remove, list mine.
6. My names: every name my wallet owns, listed or not.

### Listings (phase 5)
1. Seller signs an EIP712 order: token, price in USDT (6 decimals), fee 2.5%, start, end, salt.
2. Backend verifies the signature, ownership and approval, then stores the order. One active order per name.
3. Cancel (free, off chain: the backend stops serving it).
4. Expiry: orders end on their own; a scheduled sweep marks them expired.
5. Every change writes a listing event (listed, cancelled, expired, invalidated, filled).

### History (phase 6)
1. One merged feed of my purchases, sales, listings and cancellations, newest first.
2. Filters: type list, date range (`from`, `to`, UTC days), search. Totals per type.
3. Summary for a period (all, 7d, 30d, 90d, this month, this year): spent, earned, purchases, sold, pending.

### Chain sync (phase 7)
1. A poller reads `Transfer` events from the domain contract, block by block, and keeps ownership current.
2. If a listed name moves to someone else, its order becomes invalidated.
3. Safe to run twice at once; safe to restart at any point.

### Payments and settlement (phase 8)
1. Buyer pays for a listing with Stripe Checkout in test mode.
2. A Stripe webhook (signature checked on the raw body) marks the order paid and asks the seller to transfer.
3. The poller sees the transfer to the buyer's wallet and completes the sale, recording a transaction with price, fee and seller amount.
4. If the seller doesn't transfer within 48 hours, the sale becomes refund due, and an admin marks it refunded.

### Files, email and hardening (phase 9)
1. Avatar upload straight to S3 with a presigned URL.
2. Email: verify email address, "your name sold", "transfer your name" reminder.
3. Rate limits (stricter on login and nonce), helmet, CORS allow list, request ids in logs.

### Deployment (phase 10)
1. Docker image, ECS Fargate, RDS Postgres, Secrets Manager, CloudWatch logs, all in Terraform.
2. GitHub Actions: tests on every push, deploy on main.

## Out of scope

1. Real money, mainnet, or real domain registration.
2. Seaport itself (optional stretch at the end of phase 5).
3. Auctions, offers, bids.
4. Google or Twitter login (stretch).
5. Microservices, queues, Kubernetes. One NestJS app and one Postgres is the right size.

## Definition of done for the whole project

1. A stranger can sign up on your deployed frontend, link a test wallet, list a name, buy one with a Stripe test card, and see both sides in history.
2. `npm test` and the e2e suite pass from a clean clone against a fresh database.
3. You can draw the request path of any endpoint on a whiteboard, and explain what happens when two poller copies run at once.
