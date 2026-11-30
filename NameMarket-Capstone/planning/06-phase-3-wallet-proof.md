# Phase 3: Wallet Proof

## Goal

A user links one wallet by proving they control it, and that proof travels inside their access token so wallet actions can be checked without a database read.

## What you'll learn

Message signing and recovery with ethers v6, nonces and replay protection, single use tokens with conditional updates, custom JWT claims, a guard with a time window. This is the exact flow you integrate on the frontend at work (`ensureWalletVerified`, `prove-wallet`).

## Endless reference

1. Notes: cluster 12 `02-wallet-verification-and-the-verified-wallet-guard.md`; cluster 01 `03-web3-wallet-auth.md`; cluster 02 `02-wallet-address-and-web3-linkage.md`.
2. Code: `src/components/marketplacev2/wallet-verification/`, and on the frontend `src/lib/marketplace-order-client.ts` (`ensureWalletVerified`, `isWalletVerificationFresh`).

## Scope

1. `GET /wallets/nonce`: creates a nonce for the signed in user, valid 5 minutes.
2. The message to sign is built by the server and includes the domain, the nonce, the user id and an issued at time, so a signature can't be reused on another site or account. Same shape as Sign In With Ethereum (EIP4361); read it, then decide whether to follow it exactly.
3. `POST /wallets/prove` `{ address, signature }`:
   1. Mark the nonce used with `UPDATE … SET used_at = now() WHERE nonce = $1 AND used_at IS NULL AND expires_at > now()`; zero rows updated means 400 `NONCE_INVALID`. This is how single use is guaranteed under concurrency.
   2. Recover the signer with `ethers.verifyMessage` and compare lowercase.
   3. Link the wallet: 409 `WALLET_TAKEN` if another user owns it, 409 `WALLET_LIMIT` if this user already has a different one.
   4. Issue a new access token with `walletAddress` and `walletVerifiedAt` claims, and make `/auth/refresh` carry them forward.
4. `VerifiedWalletGuard`: passes only when the token has a wallet claim verified less than one hour ago; otherwise 403 `WALLET_NOT_VERIFIED`.
5. `GET /wallets/me`.

## Acceptance criteria

1. A signature for nonce A can't be used with nonce B; a nonce can't be used twice, even by two requests at the same moment.
2. A signature from a different wallet than `address` is rejected.
3. After an hour, wallet routes return 403 `WALLET_NOT_VERIFIED` until the user proves again, while ordinary routes keep working.
4. Refresh keeps the wallet claims; logging in again with a password does not.

## Tests to write

1. Unit: message builder, signature recovery with a wallet created by `ethers.Wallet.createRandom()` inside the test (no browser needed), guard timing with a fake clock.
2. e2e: the full nonce, sign, prove flow; replay; concurrent use of one nonce; wrong signer; expiry of the proof.

## Compare with Endless

Endless chose a one hour window on 15 September 2026 (note 02). Write down what a shorter or longer window would cost users and security. Then read your own frontend code that reacts to `WALLET_NOT_VERIFIED`; you now know exactly why it exists.

## Frontend

Connect with wagmi, request the nonce, `signMessage`, prove, then show the verified state and a "verify again" prompt when a wallet route returns 403.
