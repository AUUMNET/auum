# Network details

## Testnet: build here

| | |
|---|---|
| Network name | `AUUM Testnet` |
| RPC URL | `https://wallet.auum.net/` |
| Chain ID | `787878` (`0xc05a6`) |
| Currency symbol | `AUUM` |
| Explorer | [wallet.auum.net/explorer](https://wallet.auum.net/explorer) |

**MetaMask:** open the network list, choose **Add a custom network**, and type in the values above.

**Free test coins:** [wallet.auum.net/dex](https://wallet.auum.net/dex), or from a terminal:

```bash
curl -X POST https://wallet.auum.net/evm/faucet -d '{"to":"0xYourAddress"}'
```

You get 10 test AUUM, once an hour for each address.

## Mainnet: FMBC Mail only, for now

| | |
|---|---|
| Network name | `AUUM Mainnet` |
| RPC URL | `https://main.auum.net/` |
| Chain ID | `787877` (`0xc05a5`) |
| Currency symbol | `AUUM` |

The mainnet started on 24 December 2026. [FMBC Mail](https://mail.auum.net) is the only application on it. Others move over when they are ready. There is no public mainnet explorer yet.

AUUM has no value and is not for sale on either network. Never send real funds to a testnet address.

## Good to know

- **Fees:** the usual gas price is 1 gwei. A simple payment uses 21,000 gas, which is 0.000021 AUUM.
- **Blocks are made when there is work to do.** If nobody sends anything, no block is made. A quiet chain is not a stuck chain.
- **Test tokens can have any name.** Anyone can create one, so a token called `USDC` or `ETH` on the testnet has nothing to do with the real one.
