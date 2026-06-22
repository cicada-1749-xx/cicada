# CICADA — curl Command Reference
> All commands in development order. Replace placeholder values with your own.

---

## 1. Server Health

```bash
curl http://localhost:1749/api/ping
```

---

## 2. Key Generation & Validation

```bash
# generate a new 12-word wallet
curl -X POST http://localhost:1749/api/keys/generate \
  -H "Content-Type: application/json" \
  -d '{"strength": 128}'

# generate a new 24-word wallet
curl -X POST http://localhost:1749/api/keys/generate \
  -H "Content-Type: application/json" \
  -d '{"strength": 256}'

# validate a mnemonic (checksum check)
curl -X POST http://localhost:1749/api/keys/validate \
  -H "Content-Type: application/json" \
  -d '{"mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"}'

# restore master node from existing mnemonic
curl -X POST http://localhost:1749/api/keys/restore \
  -H "Content-Type: application/json" \
  -d '{"mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"}'

# restore with optional passphrase (25th word)
curl -X POST http://localhost:1749/api/keys/restore \
  -H "Content-Type: application/json" \
  -d '{"mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about", "passphrase": "yourpassphrase"}'
```

---

## 3. Address Derivation

```bash
# derive addresses for ALL chains — first address
curl -X POST http://localhost:1749/api/address/all \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"
  }'

# derive first 3 ETH addresses
curl -X POST http://localhost:1749/api/address/eth \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "count": 3
  }'

# derive BTC addresses on testnet
curl -X POST http://localhost:1749/api/address/btc \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "testnet": true,
    "count": 3
  }'

# derive LTC addresses
curl -X POST http://localhost:1749/api/address/ltc \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "count": 3
  }'

# derive SOL addresses
curl -X POST http://localhost:1749/api/address/sol \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "count": 3
  }'

# derive with specific account + address index
curl -X POST http://localhost:1749/api/address/btc \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "account": 0,
    "index": 5,
    "count": 3
  }'

# derive change addresses (change = 1)
curl -X POST http://localhost:1749/api/address/btc \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "change": 1,
    "count": 3
  }'
```

---

## 4. Wallet Storage

```bash
# save encrypted wallet to disk
curl -X POST http://localhost:1749/api/storage/save \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "password": "test1234",
    "label": "test-wallet"
  }'

# save with passphrase and label
curl -X POST http://localhost:1749/api/storage/save \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "password": "test1234",
    "passphrase": "optional25thword",
    "label": "my-main-wallet"
  }'

# list all saved wallet files
curl http://localhost:1749/api/storage/list

# load a wallet (correct password)
curl -X POST http://localhost:1749/api/storage/load \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "test-wallet.cicada",
    "password": "test1234"
  }'

# load a wallet (wrong password — should return 401)
curl -X POST http://localhost:1749/api/storage/load \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "test-wallet.cicada",
    "password": "wrongpassword"
  }'
```

---

## 5. Network — Prices & Fees

```bash
# all coin prices in USD
curl "http://localhost:1749/api/network/prices"

# prices in multiple currencies
curl "http://localhost:1749/api/network/prices?currencies=usd,eur,gbp"

# BTC fee estimate (sat/vbyte)
curl "http://localhost:1749/api/network/fees/btc"

# ETH fee estimate (gwei)
curl "http://localhost:1749/api/network/fees/eth"

# SOL fee estimate (lamports)
curl "http://localhost:1749/api/network/fees/sol"

# LTC fee estimate
curl "http://localhost:1749/api/network/fees/ltc"

# BTC testnet fees
curl "http://localhost:1749/api/network/fees/btc?testnet=true"

# ETH testnet (sepolia) fees
curl "http://localhost:1749/api/network/fees/eth?testnet=true"

# price chart — BTC last 7 days
curl "http://localhost:1749/api/network/chart/btc?days=7"

# price chart — ETH last 30 days in EUR
curl "http://localhost:1749/api/network/chart/eth?days=30&currency=eur"

# price chart — SOL last 24 hours
curl "http://localhost:1749/api/network/chart/sol?days=1"
```

---

## 6. Network — Balances

```bash
# BTC mainnet balance
curl -s "http://localhost:1749/api/network/balance/btc/bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh" | jq .

# BTC testnet balance (your address)
curl -s "http://localhost:1749/api/network/balance/btc/YOUR_TESTNET_ADDRESS?testnet=true" | jq .

# LTC balance
curl -s "http://localhost:1749/api/network/balance/ltc/LUWPbpM43E2p7ZSh8cyTBEkvpHmr3cB8Ez" | jq .

# ETH mainnet balance (Vitalik's address — always funded)
curl -s "http://localhost:1749/api/network/balance/eth/0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045" | jq .

# ETH testnet (sepolia) balance
curl -s "http://localhost:1749/api/network/balance/eth/YOUR_ETH_ADDRESS?testnet=true" | jq .

# SOL mainnet balance
curl -s "http://localhost:1749/api/network/balance/sol/9xQeWvG816bUx9EPjHmaT23yvVM2ZWbrrpZb9PusVFin" | jq .

# SOL devnet balance
curl -s "http://localhost:1749/api/network/balance/sol/YOUR_SOL_ADDRESS?testnet=true" | jq .

# ETH ERC-20 token balance (USDT on mainnet)
curl -s "http://localhost:1749/api/network/eth/token/0xdAC17F958D2ee523a2206206994597C13D831ec7/YOUR_ETH_ADDRESS" | jq .

# SOL SPL token balance (USDC on mainnet)
curl -s "http://localhost:1749/api/network/sol/token/EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v/YOUR_SOL_ADDRESS" | jq .
```

---

## 7. Network — History & Transactions

```bash
# BTC transaction history (first tx only, piped through jq)
curl -s "http://localhost:1749/api/network/history/btc/bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh" \
  | jq '. | {count: .count, first: .history[0]}'

# full BTC history
curl -s "http://localhost:1749/api/network/history/btc/YOUR_BTC_ADDRESS" | jq .

# ETH history
curl -s "http://localhost:1749/api/network/history/eth/YOUR_ETH_ADDRESS" | jq .

# SOL history
curl -s "http://localhost:1749/api/network/history/sol/YOUR_SOL_ADDRESS" | jq .

# LTC history
curl -s "http://localhost:1749/api/network/history/ltc/YOUR_LTC_ADDRESS" | jq .

# look up a specific transaction by txid
curl -s "http://localhost:1749/api/network/tx/btc/TX_ID_HERE" | jq .
curl -s "http://localhost:1749/api/network/tx/eth/TX_HASH_HERE" | jq .
curl -s "http://localhost:1749/api/network/tx/sol/SIGNATURE_HERE" | jq .

# ETH nonce for an address
curl -s "http://localhost:1749/api/network/eth/nonce/YOUR_ETH_ADDRESS" | jq .

# SOL recent blockhash
curl -s "http://localhost:1749/api/network/sol/blockhash" | jq .
```

---

## 8. Transaction Building & Signing

> Build returns signed raw tx for review. Does NOT broadcast.
> Broadcast is a separate call — user confirms first.

```bash
# ── ETH — build + sign (does not broadcast) ──────────────────

curl -s -X POST http://localhost:1749/api/tx/build/eth \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "your twelve word mnemonic here",
    "toAddress": "0x000000000000000000000000000000000000dEaD",
    "amountWei": "1000000000000000",
    "maxFeePerGas": "5",
    "testnet": true
  }' | jq .

# ETH mainnet send
curl -s -X POST http://localhost:1749/api/tx/build/eth \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "your twelve word mnemonic here",
    "toAddress": "RECIPIENT_ADDRESS",
    "amountWei": "10000000000000000",
    "maxFeePerGas": "10",
    "maxPriorityFee": "1.5",
    "gasLimit": 21000,
    "testnet": false
  }' | jq .

# ETH ERC-20 token transfer
curl -s -X POST http://localhost:1749/api/tx/build/eth/token \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "your twelve word mnemonic here",
    "contractAddress": "0xdAC17F958D2ee523a2206206994597C13D831ec7",
    "toAddress": "RECIPIENT_ADDRESS",
    "amount": "10.5",
    "decimals": 6,
    "maxFeePerGas": "10",
    "testnet": false
  }' | jq .

# ── BTC — build + sign ────────────────────────────────────────

curl -s -X POST http://localhost:1749/api/tx/build/btc \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "your twelve word mnemonic here",
    "fromAddress": "YOUR_BTC_ADDRESS",
    "toAddress": "RECIPIENT_BTC_ADDRESS",
    "amountSats": 10000,
    "feeRate": 2,
    "addressType": "native",
    "testnet": true
  }' | jq .

# ── LTC — build + sign ────────────────────────────────────────

curl -s -X POST http://localhost:1749/api/tx/build/ltc \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "your twelve word mnemonic here",
    "fromAddress": "YOUR_LTC_ADDRESS",
    "toAddress": "RECIPIENT_LTC_ADDRESS",
    "amountLits": 100000,
    "feeRate": 10,
    "addressType": "native",
    "testnet": true
  }' | jq .

# ── SOL — build + sign ────────────────────────────────────────

curl -s -X POST http://localhost:1749/api/tx/build/sol \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "your twelve word mnemonic here",
    "toAddress": "RECIPIENT_SOL_ADDRESS",
    "amountLamports": 1000000,
    "testnet": true
  }' | jq .
```

---

## 9. Broadcast

```bash
# broadcast ETH (rawHex from build step)
curl -s -X POST http://localhost:1749/api/tx/broadcast/eth \
  -H "Content-Type: application/json" \
  -d '{
    "rawHex": "0x_SIGNED_TX_HEX_FROM_BUILD",
    "testnet": true
  }' | jq .

# broadcast BTC
curl -s -X POST http://localhost:1749/api/tx/broadcast/btc \
  -H "Content-Type: application/json" \
  -d '{
    "rawHex": "SIGNED_TX_HEX_FROM_BUILD",
    "testnet": true
  }' | jq .

# broadcast LTC
curl -s -X POST http://localhost:1749/api/tx/broadcast/ltc \
  -H "Content-Type: application/json" \
  -d '{
    "rawHex": "SIGNED_TX_HEX_FROM_BUILD",
    "testnet": true
  }' | jq .

# broadcast SOL (uses encoded base64, not rawHex)
curl -s -X POST http://localhost:1749/api/tx/broadcast/sol \
  -H "Content-Type: application/json" \
  -d '{
    "encoded": "BASE64_ENCODED_TX_FROM_BUILD",
    "testnet": true
  }' | jq .
```

---

## 10. Direct Provider Calls (debugging)

```bash
# test blockstream directly (bypasses cicada)
curl -s "https://blockstream.info/api/address/bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh" | jq .

# force IPv4
curl -4 -s "https://blockstream.info/api/address/bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh" | jq .

# mempool.space fee estimate directly
curl -s "https://mempool.space/api/v1/fees/recommended" | jq .

# coingecko prices directly
curl -s "https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum,solana,litecoin,monero&vs_currencies=usd" | jq .
```

---

## Notes

- Replace `YOUR_*` placeholders with real addresses from your derived keys
- All testnet calls use `?testnet=true` or `"testnet": true` in the body
- Build never broadcasts — always a separate `/broadcast` call
- Pipe through `| jq .` for readable output, `| jq .field` for specific fields
- Port is `1749` as set in `.env`
