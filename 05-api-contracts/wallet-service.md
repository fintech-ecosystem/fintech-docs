# Wallet Service Contract Notes

## Purpose

Wallet service owns customer wallet lifecycle and requests money movement through the ledger.

## Main APIs

| Method | Path | Purpose |
|---|---|---|
| GET | `/wallets/me` | Get current customer wallet |
| POST | `/wallets` | Create wallet after KYC approval |
| POST | `/wallets/{walletId}/transfers` | Request wallet-to-wallet transfer |
| POST | `/wallets/{walletId}/freeze` | Freeze wallet |
| POST | `/wallets/{walletId}/close` | Close wallet |

## Main Events

* wallet.created.v1
* wallet.frozen.v1
* wallet.transfer_requested.v1
* wallet.transfer_completed.v1
* wallet.transfer_failed.v1

## Notes

* Wallet service does not store source-of-truth financial balance.
* Transfer command must require `Idempotency-Key`.
* Balance summary should be derived from ledger-service or a read model.
