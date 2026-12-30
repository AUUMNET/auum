# Post-quantum design

A large enough quantum computer could work out a private key from a public one. Nobody knows when one will exist. Blockchains publish public keys forever, so we started early.

## The rule: always both

Every post-quantum signature on AUUM is a pair: a classical Ed25519 signature **and** a post-quantum one over the same message. Both must be valid. Breaking one is not enough.

This is not a promise of safety against every future attack. It adds a published standard beside the one already in use.

## Where it is used

| Part | What it uses | Status |
|---|---|---|
| Blocks | Ed25519 + ML-DSA-65 (FIPS 204) | Every new block, on both networks |
| `pq…` accounts | Ed25519 + ML-DSA-65 | Testnet |
| `pqh…` accounts | Ed25519 + SLH-DSA-SHA2-128s (FIPS 205) | Testnet |
| EVM transactions, type `0x50` | Either pair above, in place of secp256k1 | Testnet |
| Links between our own nodes | X25519 + ML-KEM-768 (FIPS 203) | Running |

**Still classical:** MetaMask accounts, older Ed25519-only accounts and website certificates.

## Switched on without a restart of history

The testnet moved to double signatures at **block 13,078** on 22 December 2026. The chain was already running. Nothing was reset and old accounts still work.

| Block | Signature |
|---|---|
| 13,077 | 64 bytes, Ed25519 |
| 13,078 | 3,373 bytes, Ed25519 (64) + ML-DSA-65 (3,309) |

## Check a block by hand

[auum-verify](https://github.com/AUUMNET/auum-verify) does this for you. To write your own checker:

1. **Fetch the block** as raw text: `https://wallet.auum.net/chain?from=13078&limit=1`
2. **Hash the contents.** `actions_hash` is the SHA-256 of the `actions` list, using its exact text from the response.
3. **Hash the header.** Write this JSON with no spaces and the keys in alphabetical order, then take its SHA-256. The result must equal the block's `hash`. Leave out `proposer` or `state_root` if it is null.

   ```json
   {"actions_hash":"…","index":13078,"prev_hash":"…","proposer":"…","state_root":"…","timestamp":1797931158}
   ```

4. **Build the signed message.**

   | Block | Message |
   |---|---|
   | 3,020 to 13,077 | `auum-block:v1:787878:<hash>` |
   | 13,078 and later | `AUUM-PQ-v1\|787878\|auum-block:v1:787878:<hash>` |

5. **Check the signature** against the validator's public key, which is written in [networks.js](https://github.com/AUUMNET/auum-verify/blob/main/src/networks.js).

   | Bytes | Check |
   |---|---|
   | First 64 | Ed25519 |
   | Next 3,309 | ML-DSA-65, with the context string `AUUM-hybrid-v1` |

Blocks before 3,020 were not signed. They are protected by the hash links that lead to the signed blocks after them.
