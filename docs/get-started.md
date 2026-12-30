# Get started

Five minutes, in your browser. Everything here is on the testnet, so nothing costs money.

## 1. Open a wallet

Go to [wallet.auum.net/wallet](https://wallet.auum.net/wallet), create an account and lock it with a password. The key is made in your browser and stays there.

Testnet demo only: never paste a key that holds real funds.

## 2. Get free test coins

Press the faucet button. You get 50 test AUUM, once an hour.

## 3. Send some

Send a few to another address, then find your payment in the [explorer](https://wallet.auum.net/explorer).

## 4. Trade

Open the [DEX](https://wallet.auum.net/dex). Connect MetaMask ([network details](network.md)) or create a post-quantum account on the page. Swap, add to a pool, or open a perpetual position with test coins.

## 5. Deploy a contract

**In the browser:** [wallet.auum.net/contracts](https://wallet.auum.net/contracts) launches a standard token without writing code.

**From your computer:**

```bash
git clone https://github.com/AUUMNET/auum-examples
cd auum-examples
npm install
npm run deploy
```

This gets free test coins, puts a small Solidity contract on the testnet, calls it, and reads the result back.

## Next

- [More examples](https://github.com/AUUMNET/auum-examples): send, swap, watch blocks
- [RPC reference](rpc.md)
- [Run your own node](run-a-node.md)
