# Run a node

A node keeps its own full copy of the testnet and checks every block itself. You do not have to take anyone's word for the chain's state.

## Linux (x86-64)

```bash
curl -fLo telecanor-chain https://wallet.auum.net/download/telecanor-chain-linux-x86_64
chmod +x telecanor-chain
./telecanor-chain --p2p-port 7000 --rpc-port 8000 \
  --peers 122.175.43.90:7001 --data-dir ./data
```

Wait for it to catch up, then compare it with ours:

```bash
curl -s http://localhost:8000/status
curl -s https://wallet.auum.net/status
```

The same `height` and `hash` means your copy matches.

| Option | Meaning |
|---|---|
| `--p2p-port` | Port that other nodes connect to |
| `--rpc-port` | Port for wallets, tools and the built-in pages |
| `--peers` | Nodes to connect to, separated by commas |
| `--data-dir` | Where the chain is saved. Without it, everything is lost when the program stops |

## Windows and Mac

There is an installer for each at [wallet.auum.net/run-a-node](https://wallet.auum.net/run-a-node). It uses [Docker Desktop](https://www.docker.com/products/docker-desktop/), which must be installed first.

## No install at all

The [light client](https://wallet.auum.net/light-client) proves one account's balance in your browser.

## What a node does not do

It does not make blocks and it does not earn anything. TeleCanor makes the blocks today.
