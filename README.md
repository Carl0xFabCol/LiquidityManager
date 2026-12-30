# LiquidityManager

> [!NOTE]
> Learning exercise from 2025, kept for reference and no longer maintained. Not audited: do not use it with real funds.
> For my current work, see [nft-marketplace](https://github.com/Carl0xFabCol/nft-marketplace).

A Solidity contract that wraps the Uniswap V2 router. It can:

- swap tokens (`swapTokens`);
- add liquidity with both tokens of a pool (`addLiquidity`);
- add liquidity starting from only one of them (`addLiquiditySingleToken`);
- remove liquidity (`removeLiquidity`).

Built with [Foundry](https://book.getfoundry.sh/). The contract is in `src/LiquidityManager.sol` and its tests in `test/`.
