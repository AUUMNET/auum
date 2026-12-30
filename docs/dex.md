# The exchange inside the chain

On most chains, an exchange is a contract that sits on top. On AUUM, it is part of the node. Every node checks every trade as it checks every payment. A few other chains, such as Stellar and Hyperliquid, build trading in too.

Try it: [wallet.auum.net/dex](https://wallet.auum.net/dex). It runs on the testnet, with test coins only.

## Swaps and pools

- **Pricing:** `x · y = k`, with a 0.3% fee that stays in the pool for the people who supplied it.
- **All or nothing:** if the price moves past your limit, the swap fails and you pay only gas.
- **Reached like a contract:** send a normal transaction to the address below. MetaMask, ethers and any other Ethereum tool can do it.

### Interface

Address: `0x0000000000000000000000000000000000000a33`

Tokens are numbers. **AUUM is always `0`.**

```solidity
interface IAuumDex {
    // Read
    function tokenCount() external view returns (uint256);
    function tokenInfo(uint32 id) external view returns (bytes32 symbol, uint8 decimals, uint256 supply);
    function tokenBalance(uint32 token, address owner) external view returns (uint256);
    function getReserves(uint32 a, uint32 b) external view returns (uint256 reserveA, uint256 reserveB, uint256 shares);
    function quote(uint32 tokenIn, uint32 tokenOut, uint256 amountIn) external view returns (uint256 amountOut);
    function lpBalance(uint32 a, uint32 b, address owner) external view returns (uint256);

    // Write
    function createToken(bytes32 symbol, uint8 decimals, uint256 supply) external returns (uint32 id);
    function transferToken(uint32 token, address to, uint256 amount) external returns (bool);
    function swapExactIn(uint32 tokenIn, uint32 tokenOut, uint256 amountIn, uint256 minAmountOut, uint256 deadline)
        external payable returns (uint256 amountOut);
    function addLiquidity(uint32 tokenA, uint32 tokenB, uint256 amountADesired, uint256 amountBDesired,
        uint256 amountAMin, uint256 amountBMin, uint256 deadline)
        external payable returns (uint256 amountA, uint256 amountB, uint256 shares);
    function removeLiquidity(uint32 tokenA, uint32 tokenB, uint256 liquidity,
        uint256 amountAMin, uint256 amountBMin, uint256 deadline)
        external returns (uint256 amountA, uint256 amountB);
}
```

- When you pay in AUUM, send the same amount as the transaction's `value`.
- `deadline` is a Unix time in seconds. `0` means no deadline.
- `createToken` costs 1 test AUUM, which is burned.
- Call it from a wallet or a program. The address has no contract code, so calls from inside another contract do not reach it.

Working code: [04-swap-on-the-dex.js](https://github.com/AUUMNET/auum-examples/blob/main/js/04-swap-on-the-dex.js).

## Perpetual futures

- Long or short any token that has a pool with AUUM, at 1x to 20x.
- A shared vault takes the other side of each trade. Anyone can add test coins to it.
- Margin and liquidations use a 5-minute moving average of the pool price, so one large swap cannot trigger them.
- Each trade costs 0.10% of the position.

**Limits today:** market orders only. Prices come from our own pools and no outside feed, and the pools are small, so a patient trader could move a price. Use it to learn, not to judge a market.
