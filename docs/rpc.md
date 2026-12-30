# RPC reference

AUUM answers the standard Ethereum JSON-RPC, so ethers, viem, web3.py, MetaMask and similar tools can connect.

- Testnet: `https://wallet.auum.net/`
- Mainnet: `https://main.auum.net/`

```bash
curl -s https://wallet.auum.net/ -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_blockNumber","params":[]}'
```

## Methods

| Group | Methods |
|---|---|
| Network | `eth_chainId` `net_version` `net_listening` `web3_clientVersion` `eth_syncing` |
| Blocks | `eth_blockNumber` `eth_getBlockByNumber` `eth_getBlockByHash` `eth_getBlockTransactionCountByNumber` `eth_getBlockTransactionCountByHash` |
| Accounts | `eth_getBalance` `eth_getTransactionCount` `eth_getCode` `eth_getStorageAt` |
| Transactions | `eth_sendRawTransaction` `eth_getTransactionByHash` `eth_getTransactionReceipt` `eth_getTransactionByBlockNumberAndIndex` `eth_getTransactionByBlockHashAndIndex` |
| Calls and fees | `eth_call` `eth_estimateGas` `eth_gasPrice` `eth_maxPriorityFeePerGas` `eth_feeHistory` |
| Events | `eth_getLogs` |

**Limits**

- One transaction can use up to 6,000,000 gas.
- `eth_getLogs` covers up to 10,000 blocks and returns up to 10,000 events.
- Send classic transactions with a chain ID. EIP-1559 transactions are not accepted; most tools choose the right type by themselves.
- There is no WebSocket address yet. Ask for new blocks every few seconds instead, as [this example](https://github.com/AUUMNET/auum-examples/blob/main/js/05-watch-blocks.js) does.
- Too many requests in a short time are refused.

## Native data (testnet)

These show the chain's own blocks, including the signatures.

| Address | What you get |
|---|---|
| `GET /status` | Newest block height, hash and state root |
| `GET /chain?from=13078&limit=1` | Full blocks, starting at a height |
| `GET /light/headers?from=13078&limit=1` | Block headers only |
| `GET /light/proof/evm/{address}` | Balance of a `0x…` account, with its Merkle proof |
| `GET /light/proof/auum/{address}` | Balance of a native account, with its Merkle proof |
