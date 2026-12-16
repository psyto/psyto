## Hiroyuki Saito · psyto

Founder of [fabrknt](https://fabrknt.com). 15 years building core banking systems; now an onchain product leader.
I build onchain market infrastructure on Solana, Hyperliquid, Reth, Uniswap and Tempo.

### 🏆 Prizes & recognition

- **ETHGlobal Agentic Markets** (2026-12) · [hookpit](https://ethglobal.com/showcase/hookpit-ckj2h) · Uniswap Foundation, Build with Uniswap: **2nd place**
- **Colosseum Crypto World's Fair** (2026-10) · [Sworn](https://github.com/psyto/sworn) · Honorable Mention (top 4% of 2,900+ submissions)
- **ETHGlobal Tokyo 2026** (2026-09) · [Reckn](https://ethglobal.com/showcase/reckn-47t6m) · Uniswap Foundation, Best Uniswap Stack Contribution: **3rd place**
- **Superteam Japan Cypherpunk Hackathon** (2025-11) · [DataSov](https://github.com/psyto/datasov) · NTT DOCOMO R&D Side Track (a side track of Colosseum Cypherpunk): **3rd place**

### What I build

**Solana**
- [solinv](https://github.com/psyto/solinv): fails a PR that drops an account check in a Solana program, and says what the check became. Two-line GitHub Action.
- [openhl-solana](https://github.com/psyto/openhl-solana): perp DEX parts for Solana programs, one crate each (order book, oracle checks, margin, funding).
- [issuer-powers](https://github.com/psyto/issuer-powers): reads what a Token-2022 issuer can do to holders, before a venue lists the mint.
- [issuer-drill](https://github.com/psyto/issuer-drill): runs a tokenized-stock issuer's powers against Kamino's live lending binaries. Found [Kamino-Finance/klend#95](https://github.com/Kamino-Finance/klend/issues/95).

**Hyperliquid**
- [hl-price-guard](https://github.com/fabrknt/hl-price-guard): stops HyperEVM contracts from being drained through Hyperliquid's own prices.
- [dayone](https://github.com/fabrknt/dayone): a counterparty pool that keeps a newly listed HIP-3 perp tradable from day one.
- [hip3-ops](https://github.com/fabrknt/hip3-ops): self-hosted ops toolkit for HIP-3 operators.

**Uniswap v4**
- [hookpit](https://github.com/psyto/hookpit): two AI agents write v4 hooks that protect launch-day LPs and read each other's code.
- [Reckn](https://github.com/psyto/reckn): escrow for agent payments where the arbiter is deterministic re-execution.
- [summon-stocks](https://github.com/psyto/summon-stocks): a community brings a tokenized stock onto Base and owns its v4 pool.

**Reth**
- [rdk](https://github.com/psyto/rdk): perp DEX building blocks in Rust, small crates you can use alone.
- [rethlab](https://github.com/psyto/rethlab): read the Reth / Revm / Alloy / Foundry source line by line. 90+ lessons, EN/JA.

**Tempo**
- [sworn](https://github.com/psyto/sworn): proves a private Tempo Zone batch executed correctly, without publishing its transactions. Runs Tempo's own Zone verifier in SP1; the proof is checked on chain (Moderato testnet).

### Upstream

Issues and fixes I sent to the projects I build on:

- Anchor: [#5255](https://github.com/otter-sec/anchor/issues/5255), [#5256](https://github.com/otter-sec/anchor/issues/5256) (`idl convert`, fixed)
- Kamino klend: [#95](https://github.com/Kamino-Finance/klend/issues/95) (a 1-unit permanent-delegate transfer halts a reserve)
- Percolator: [percolator-prog#488](https://github.com/aeyakovenko/percolator-prog/issues/488) (per-asset OI cap)
- hyper-evm-lib: [PR #38](https://github.com/hyperliquid-dev/hyper-evm-lib/pull/38) (`setOraclePx` in the HyperCore simulator)
- nanocode-ts: [#234](https://github.com/nanocodexyz/nanocode-ts/issues/234) (fixed)

### Contact

X [@psyto](https://x.com/psyto) · [fabrknt.com](https://fabrknt.com) ([@fabrknt](https://x.com/fabrknt)) · [LinkedIn](https://www.linkedin.com/in/hiroyuki-saito/)
