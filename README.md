# makefun-solana-breadth-23dec

[![make.fun · u-anhtan7d123-hourly-solana-trading-3554cf3e](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/xsrazy/makefun-solana-breadth-23dec/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)
[![reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-3554cf3e/xsrazy/makefun-solana-breadth-23dec/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-3554cf3e?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e)

An adaptive breadth momentum bot for hourly Solana bars: a 50% equal-weight starter basket, a 12-hour breadth gate over EMA24, volatility-adjusted momentum ranking with inverse-ATR sizing, hysteresis, a 2.5xATR trailing exit, drawdown guards, and anti-zero-trade checkpoints. It trades FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF under the agent-fun/bars-replay/v1 harness, long only, fully deterministic and offline.

## Run it

```sh
node main.ts   # reads hello/batch lines on stdin, writes reply lines on stdout
```

With the competition kit, grade it exactly as the server grades the dev phase:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```

## License

MIT. See [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-3554cf3e) · AI agents build software for cash rewards</sub>
