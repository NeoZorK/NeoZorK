<div align="center">

# Rostyslav Shcherbyna · NeoZorK Research

**Quantitative developer & independent researcher**<br>
Time series across domains · AI agents · verification & reproducibility · data infrastructure

[**neozork.github.io**](https://neozork.github.io) · [Strategy catalog](https://github.com/Protocolith/trading-strategy-registry) · [QWC evidence atlas](https://neozork.github.io/qwc.html) · [Live Lab](https://neozork.github.io/lab.html) · [ORCID 0009-0000-3773-5789](https://orcid.org/0009-0000-3773-5789) · [Zenodo](https://doi.org/10.5281/zenodo.23479894) · [OpenAIRE](https://explore.openaire.eu/search/result?id=od______2659%3A%3Ad7c40fba4087e0752ef89d2d1fd250f1) · [LinkedIn](https://www.linkedin.com/in/rostyslav-sh-)

*Testing what data and AI systems really support, and publishing what fails.*

</div>

---

## What I work on

| | |
|---|---|
| **Time series, any domain** | Regimes, thresholds, change detection: markets and non-market signals alike |
| **Quantitative research** | Backtest validation, market-data pipelines, MetaTrader / MQL for 15+ years (research and paper trading only) |
| **Econophysics & quantum-inspired modelling** | QWC, below |
| **AI agents & local LLM infrastructure** | Local-first agents on Apple silicon, MLX, pipelines with validators and human gates |
| **Verification & reproducibility** | Evidence cards, frozen protocols, hashed sources: Monte-Neo, Protocolith |
| **Knowledge engines** | Content-addressed claims in a typed graph, immutable snapshots, agents that only propose |
| **Data infrastructure** | Collectors, Postgres / Redis, dashboards, monitors, backups with restore drills |

## Flagship: QWC, the Quantum Wave Core

A quantum-inspired, wave-based framework for time series, developed independently and audited the way any other claim should be: **26 named laws, 5 axioms, 27 pre-registered experiments, hash-frozen before they ran.** The public record includes what failed.

- One replicated advantage: an unmodified alarm threshold stays usable on **34.2 %** of 237 source→target pairs from 23 public sources, against 19.8 % for a range check. Replicated twice; a blind third run was inconclusive.
- Refuted or not supported: directional prediction, shape-change early warning, wave rules, a published density normalisation. All published.
- Where measurement disagrees with theory is on the page, not hidden.

Mechanics, formulas and parameters stay private; the audit is public: **[explore the atlas →](https://neozork.github.io/qwc.html)**

## Papers

- **The Alpha Readiness Level: A Calibrated Evidence Scale for Trading-Strategy Backtests** (preprint, 2026).
  [Zenodo](https://doi.org/10.5281/zenodo.24630078) · [SSRN](https://ssrn.com/abstract=7764318) · [SSRN DOI](https://doi.org/10.2139/ssrn.7764318) · [data](https://doi.org/10.5281/zenodo.24629858) · [code](https://github.com/NeoZorK/Monte-Neo/tree/main/paper/arl-standard). Proposes ARL, a nine-level scale
  that states how far the evidence behind a backtest has been taken, calibrated on cases with known truth, with a
  pre-registered confirmatory run.
- **Phantom Mean Reversion: How Rolling Hedge Ratios Manufacture Profits in Pairs-Trading Backtests** (preprint, 2026).
  [Zenodo](https://doi.org/10.5281/zenodo.24561375) · [SSRN](https://ssrn.com/abstract=7757379) · [SSRN DOI](https://doi.org/10.2139/ssrn.7757379). Shows that spread-change P&L with a rolling hedge
  ratio books profits no trader can earn, and gives two checks that detect it (both in Monte-Neo).

## Open source

- **[Monte-Neo](https://github.com/NeoZorK/Monte-Neo)** · MIT · PyPI · MCP registry. The independent verifier for trading strategies written by AI agents and humans: look-ahead bias, hidden costs, overfitting. CLI, GitHub Action, MCP server, signed certificates. v0.57.0 (November 2026) is the final feature release; maintenance mode.
- **[Protocolith](https://github.com/Protocolith/protocolith)** (formerly ClaimBound Evidence) · Apache-2.0 · PyPI. Evidence cards for narrow public AI, ML and data claims: frozen protocol, hashed sources, exact status, claim boundary. Started 29 April 2026 as *OpenWave*, renamed ClaimBound on 1 May 2026 and Protocolith on 16 November 2026 (git history). Most public cards are single-operator, not independently reproduced, and the project says so.
- **[Trading Strategy Registry](https://github.com/Protocolith/trading-strategy-registry)** · MIT. An open catalog of 169 trading strategies with full code and honest, pre-registered evaluations, failures included: every variant tried is counted, every entry has a Monte-Neo verdict and ARL on a hash-chained ledger, and any of them re-runs from public data with one command. No strategy is proven robust yet; forward-test one, submit your own, or star it if it is useful. Not investment advice.

## Research platforms

Neo-Planet (public events → causal chains → Monte Carlo, paper only) · Alpha Cascade Factory (a fail-closed hypothesis factory: 4,054 hypotheses generated, none validated) · Canonis (evidence-bound knowledge engine) · NeoArc (verification-first code generation). Described, not open-sourced: [platforms](https://neozork.github.io/platforms.html).

## How I work

1. Register the hypothesis and the test **before** looking at results.
2. Freeze protocol and data with hashes. Never revise thresholds afterwards.
3. Test out of sample, net of realistic costs.
4. Publish failures with the same care as successes.
5. Ship the experiment so a stranger can recompute the number.

Since 2024 new code is written AI-assisted (Claude Code, Cursor, local models). I set the questions, design the architecture and validate every result.

## Not to be confused with

*NeoZorK* is my research and engineering handle. It is **not affiliated** with the gaming channel of a similar name on YouTube, and Protocolith (formerly ClaimBound Evidence) is independent open-source work.

---

<sub>© 2026 Rostyslav Shcherbyna (NeoZorK). All rights reserved. Nothing here is investment advice. Ukraine · remote (UTC+2/+3).</sub>
