# CICADA

self-hosted, multi-chain cryptocurrency wallet that runs entirely on your machine. No cloud, no accounts, no tracking.

Supports **Bitcoin**, **Litecoin**, **Ethereum**, **Solana**, and **Monero** ( in production)

---

## HOW IT WORKS

Cicada runs a lightweight Node.js backend on your machine (`localhost:1749`) and serves a browser-based frontend. Your keys never leave your device. All encryption happens locally.

---

## GETTING STARTED

### Linux / macOS
```bash
bash wallet.sh
```
The script will detect your system, install Node.js if needed, install dependencies, start the backend, and open the wallet in your browser automatically.

### Windows
Double-click `windows.vbs`.

Node.js will be downloaded automatically if not found. Your browser will open when the server is ready.

> **Note:** Windows may show a SmartScreen warning on first run. Click **More info → Run anyway**. This is a one-time prompt.

### Android (Termux)
Install [Termux](https://termux.dev) from F-Droid, then:
```bash
bash wallet.sh
```
Open `http://localhost:1749` in your browser manually if it doesn't open automatically.

---

## FIRST RUN

On first launch you will be prompted to create a **master password**. This password encrypts your wallet sessions locally. It cannot be recovered if lost — store it somewhere safe.

---

## SECURITY

- All wallet sessions are encrypted with AES-256-GCM using your master password
- Key derivation uses scrypt (N=16384) — brute force resistant
- Mnemonics and private keys are never stored in plaintext
- Everything runs on localhost — no data leaves your machine
- The session file lives in `active-sessions/` and the backup folder in `backup/`

---

## WALLET FILES

`.cicada` files in the `backup/` folder are encrypted wallet backups. They are:

- Password-protected with AES-256-GCM
- Safe to copy between devices
- Independent of the session system — import them on any Cicada install

To move wallets between devices, copy the `.cicada` files from `backup/` and import them on the new machine.

---

## API KEYS

Cicada requires API keys for chain data. Create a `.env` file in the project root:

```
PORT=1749
ENVIRONMENT=development

ALCHEMY_KEY=your_alchemy_key
HELIUS_KEY=your_helius_key
COINGECKO_KEY=your_coingecko_key
```

- **Alchemy** — Ethereum RPC ([alchemy.com](https://alchemy.com), free tier works)
- **Helius** — Solana RPC ([helius.dev](https://helius.dev), free tier works)
- **CoinGecko** — Price feeds ([coingecko.com](https://coingecko.com), free tier works)

Bitcoin and Litecoin use public APIs (Blockstream, Blockcypher) — no key needed.

---

## SUPPORTED CHAINS

| Chain    | Send | Receive | History | Testnet |
|----------|------|---------|---------|---------|
| Bitcoin  | ✓    | ✓       | mempool.space | ✓ |
| Litecoin | ✓    | ✓       | blockchair.com | ✓ |
| Ethereum | ✓    | ✓       | etherscan.io | ✓ (Sepolia) |
| Solana   | ✓    | ✓       | solscan.io | ✓ (Devnet) |
| Monero   | —    | ✓       | xmrchain.net | ✓ (Stagenet) |

---

## STOPPING THE WALLET

### Linux / macOS / Android
Press `Ctrl+C` in the terminal running the wallet.

### Windows
Open Task Manager and end the `node.exe` process.

---

## COMING SOON

- ERC-20 and SPL token support
- DEX swap routing
- Monero send
- Windows native launcher (.exe)
- iOS support

---

## DISCLAIMER

This is experimental software. Use at your own risk. Always back up your seed phrases independently of this application. The authors are not responsible for lost funds.
