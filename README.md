# clone-lin-uniswap-v4-ndelta

Experimental **LIN** clone of Uniswap v4 `NonzeroDeltaCount` leftover
(uint64-scale unlock settlement gate).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/NonzeroDeltaCount.sol` sha256 `0ae35ca64da2527b4e1f7afa4ca10c4b65af952dc473c33b6663101e8d199f40` blob `3221df0c90942bec279c65c3302f059beeb62841` (BUSL-1.1)
  - `src/libraries/TransientStateLibrary.sol` sha256 `9835fca9df8b3f649def66835c5d7ee68de6a6cbe92bf255eb5d8b92a6a8d60e` blob `0544716b1787ad26348b2dc8df4721372a781e3d` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_ndelta.lin`](src/lin_uniswap_v4_ndelta.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_ndelta_c11.c`](test/oracles/uniswap_v4_ndelta_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_ndelta_kernel.c`](test/oracles/uniswap_v4_ndelta_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_ndelta/` and `make uniswap-v4-ndelta-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/tload/exttload. Not a production Uniswap v4 PoolManager.

Named goldens (uint64-scale leftover of increment/decrement/unlock settle):

| id | inputs | result |
|---|---|---|
| inc(0) | leftover of increment | **1** |
| apply_count(0,0,1000) | leftover of open token0 | **1** |
| apply_count(1,0,-997) | leftover of 1000-in 997-out two-currency open | **2** |
| swap_settle | leftover of both-leg settle then unlock | **1** (count=0, lock_ok) |
| lock_ok(0) / lock_ok(1) | leftover of CurrencyNotSettled | **1** / **0** |
| dec(0) | leftover of wrapping underflow | **ok=0** |
| settle-from-zero | leftover of decrement when count=0 | **ok=0** |
| open debt apply_count(0,0,-500) | leftover of take/mint | **1** |
| WAD count | leftover of uint256 | **ok=0** |

Count is a function argument (Solidity uses Yul tload/tstore of a keccak slot).
Distinct from CurrencyDelta leftover (pack + signed apply of the delta itself).

## Reproduce proofs (in lin-open)

```
make uniswap-v4-ndelta-proof
```

## Not claimed

uint256 / bytes32 / tload / tstore / exttload / keccak256 / Yul wrapping add/sub.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
CurrencyDelta leftover (cloned separately).
