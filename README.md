## c i c a d a - b e t a 

a lightweight, private, sandboxed cryptocurrency wallet




## i n s t a l l a t i o n

[releases](https://github.com/cicada-1749-xx/cicada/releases)
<details>
<summary> linux / mac </summary>

extract and run:

```bass
bash your-directory/cicada/run.sh
```
or a direct run from your file manager

</details>


<details>
<summary> windows </summary>
extract and run:

```
windows.vbs
```
</details>



<details>
<summary> android - termux </summary>

ciacada folder must exist non-zipped in the `Downloads` directory

grant termux storage access using :
```
termux-setup-storage
```

then, 
```
bash storage/downloads/cicada/run.sh
```

after first run and setup you can run subsequently in termux with

```
cicada
```

</details>

<details>
<summary> ios </summary>
not - supported
</details>



---

## s e c u r i t y

all wallet sessions are encrypted with AES-256-GCM using your master password

mnemonics and private keys are never stored in plaintext

everything runs on localhost — no data leaves your machine

basically, its secure asf


 ---

## b a c k u p

backups are written to `.cicada` files

you can find these files in `cicada/backup` or `Downloads/cicada-backup` on Android 

all `.cicada` files are password-protected with AES-256-GCM, safe to copy between devices and independent of the session system — import them on any `cicada` install

To move wallets between devices, copy the `.cicada` files from `backup/` and import them on the new machine.

---





---

## a p i - k e y s

cicada requires API keys for chain data. this beta version has required keys bundled in the package so personal keys are not necessary, yet:

if this somehow becomes a major project api keys can be applied by populating a `.env` file in the root directory with:


```
PORT=1749
ENVIRONMENT=development

ALCHEMY_KEY=your_alchemy_key
HELIUS_KEY=your_helius_key
COINGECKO_KEY=your_coingecko_key
```

[alchemy.com](https://alchemy.com)

[helius.dev](https://helius.dev)

[coingecko.com](https://coingecko.com)

free tiers are valid as at 22-06-26

---

## s u p p o r t e d - c h a i n s

| chain    | send | receive | history | testnet |
|----------|------|---------|---------|---------|
| bitcoin  | ✓    | ✓       | mempool.space | ✓ |
| litecoin | ✓    | ✓       | blockchair.com | ✓ |
| ethereum | ✓    | ✓       | etherscan.io | ✓ (Sepolia) |
| solana   | ✓    | ✓       | solscan.io | ✓ (Devnet) |
| monero   | —    | ✓       | xmrchain.net | ✓ (Stagenet) |

<details>
<summary>in production...</summary>

- monero full framework
- DEX Swap
- custom derivation/generation Paths
- ERC-20, TRC-20 and SPL token support
- custom scripts

</details>
----

# 1 7 4 9












