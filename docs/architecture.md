# Architecture

```mermaid
flowchart LR
  A["You sign<br/>on your own device"] --> B["The node checks<br/>signature, balance, nonce"]
  B --> C["A block is made<br/>and signed twice"]
  C --> D["Every node checks again<br/>same work, same answer"]
```

## One program

An AUUM node is a single Rust program. It holds the ledger, the exchange, the perpetual futures engine, an Ethereum-compatible virtual machine and the network code. There is no separate exchange contract to deploy or upgrade.

## Two ledgers, one chain

| | Native accounts | EVM accounts |
|---|---|---|
| Address | 64 hex characters, `pq…` or `pqh…` | `0x…` |
| Used by | The AUUM wallet | MetaMask, the DEX, contracts |
| Smallest unit | 1 AUUM | 10⁻¹⁸ AUUM |
| Signatures | Ed25519, or Ed25519 with a post-quantum partner | secp256k1, or type `0x50` with a post-quantum pair |

A signed action moves AUUM from one side to the other. Both sides share the same blocks and the same state.

## Blocks

- A block is made when there is something to put in it. The producer gathers what arrives within 15 milliseconds, then closes the block.
- Each block names its parent, its contents and the state that results from them, all through SHA-256.
- A node accepts a block only if it extends the last one, carries the right signatures, and gives exactly the state root it declares when the node repeats the work.
- Once accepted, a signed block is final for that node. It never swaps signed history for another version.

## State and proofs

Every block commits to the whole state through one Merkle root. The [light client](https://wallet.auum.net/light-client) uses it to prove one account's balance in a browser tab.

## Solidity

Contracts run in [revm](https://github.com/bluealloy/revm). Accounts, events and receipts behave as they do on Ethereum. Two transaction types are accepted: classic Ethereum transactions with a chain ID, and AUUM's own post-quantum type `0x50`. EIP-1559, access-list and blob transactions are not supported.

## Rule changes

Every rule change is tied to a block height built into the node. All nodes switch at the same block, and old blocks are always checked under the rules of their own time.

## Who makes the blocks

TeleCanor does, today. Anyone can run a node that follows the chain and refuses invalid blocks. Followers cannot stop the producer from going offline or leaving a transaction out. Opening block production to others is planned, and no date is set.

More detail: [whitepaper](https://auum.net/whitepaper).
