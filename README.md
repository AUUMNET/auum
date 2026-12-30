<p align="center">
  <img src="assets/banner.png" alt="AUUM: Layer 1. Built from scratch in Rust." width="100%">
</p>

<p align="center">
  <a href="https://auum.net">Website</a> ·
  <a href="https://auum.net/whitepaper">Whitepaper</a> ·
  <a href="https://wallet.auum.net/explorer">Explorer</a> ·
  <a href="https://wallet.auum.net/dex">DEX</a> ·
  <a href="docs/get-started.md">Get started</a>
</p>

**AUUM is a layer 1 blockchain written from scratch in Rust.** The exchange lives inside the chain. Solidity works. And every new block is signed twice: once with today's cryptography, once with post-quantum cryptography.

It is built by [TeleCanor Global Limited](https://telecanor.com), Hyderabad, India.

## Don't trust us. Check a block.

One command. No account, no coins, no node. You need [Node.js](https://nodejs.org) 20.19 or newer and git.

```bash
npx github:AUUMNET/auum-verify
```

<p align="center">
  <img src="assets/verify.png" alt="auum-verify checking block 13,078: contents, Ed25519 and ML-DSA-65 are all valid" width="720">
</p>

Your computer works out the block's hash again and checks both signatures by itself. Then add `--tamper` to change one second in a real block, and watch it get caught.

## What makes it different

| | |
|---|---|
| **Two signatures on every new block** | Ed25519 and ML-DSA-65 (NIST FIPS 204). A block needs both. [How it works →](docs/post-quantum.md) |
| **The exchange is the chain** | Swaps, pools and perpetual futures run in the node's own Rust code, not in a contract on top. [How it works →](docs/dex.md) |
| **Solidity ready** | Deploy with the tools you know. MetaMask connects. [Start →](docs/get-started.md) |
| **Balances you can prove** | A Merkle proof for any account, checked in your browser. [Light client →](https://wallet.auum.net/light-client) |

## Pick your path

| I want to… | Go to |
|---|---|
| Try it in five minutes | [Get started](docs/get-started.md) |
| Connect MetaMask or my app | [Network details](docs/network.md) |
| Build something | [auum-examples](https://github.com/AUUMNET/auum-examples) |
| Call the chain directly | [RPC reference](docs/rpc.md) |
| Run my own copy of the chain | [Run a node](docs/run-a-node.md) |
| Understand the design | [Architecture](docs/architecture.md) |
| Ask something simple | [Common questions](docs/faq.md) |

## Where things stand

| | Testnet `787878` | Mainnet `787877` |
|---|---|---|
| Wallet, DEX, perps, contracts | ✅ Running | Later |
| FMBC Mail | | ✅ Running |
| Two signatures on every new block | ✅ Since block 13,078 | ✅ Since block 1 |

**Not there yet, and we would rather you heard it from us:**

- No outside company has audited AUUM.
- TeleCanor makes the blocks today. Anyone can follow and check them, but outside validators are not open.
- MetaMask accounts still use classical signatures. Post-quantum accounts are made in the AUUM wallet and DEX.
- The chain's source code is not public yet.

AUUM coins have no value and are not for sale. Test coins are free.

## Contact

Questions and ideas: [auum@telecanor.com](mailto:auum@telecanor.com). Found a security problem? Please read [SECURITY.md](SECURITY.md) first.

<sub>© 2026 TeleCanor Global Limited. Nothing here is an offer or advice to buy any token.</sub>
