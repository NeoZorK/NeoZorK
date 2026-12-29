<div align="center">

# Rostyslav Shcherbyna · NeoZorK

**AI Engineering Lead · Quantitative Architect, Researcher & Developer**<br>
LLM agents · custom MCP servers · evaluation & inference economics · 15+ years of trading systems

[**LinkedIn**](https://www.linkedin.com/in/rostyslav-sh-) · [neozork.github.io](https://neozork.github.io) · [ORCID 0009-0000-3773-5789](https://orcid.org/0009-0000-3773-5789) · [Zenodo](https://doi.org/10.5281/zenodo.23479894) · [Publications](https://neozork.github.io/publications.html) · [Strategy catalog](https://github.com/Protocolith/trading-strategy-registry)

*I build software by directing AI coding agents, and I measure whether what they deliver is real.*

</div>

---

## What I do

Since mid-2024 all my code is written by AI agents under my direction. I own the problem definition, architecture,
cost budget, acceptance tests and review. That is how I run 40+ private projects and the open-source work below.

- **Multi-agent engineering.** Claude Code every day: model routing (Opus for architecture, Sonnet for code, Haiku for
  mechanical work), parallel subagents with short written briefs and state files, human approval gates for push,
  delete and publish; long jobs under launchd with resume, ETA and logs.
- **Context engineering.** Layered `CLAUDE.md` / `AGENTS.md` rules, per-project index, handoff and decision files,
  typed persistent memory: an agent resumes work from a 3 KB state file instead of re-reading the repository.
- **Custom MCP servers.** Monte-Neo (listed in the official MCP Registry), a code-search server for RAG over all my
  repositories, and an MCP server in C++ where agents may propose but only verified writes commit.
- **Claude Code plugin.** A skill, a `/verify` command and hooks, including a commit gate that denies `git commit` of a
  strategy file until its exact content has been verified ([integrations/claude-code](https://github.com/NeoZorK/Monte-Neo/tree/main/integrations/claude-code)).
- **Inference economics.** A local gateway for the OpenAI and Anthropic APIs with a Redis cache, and local tools that
  take routine work off the cloud LLM: about 7.1M tokens avoided over 7,343 logged runs (internal estimate).
- **AI security practice.** Tool output is data, not instructions; secrets and proprietary code stay out of indexes and
  context; agents cannot widen their own permissions.

**My core skill is measurement.** Fifteen years of trading systems for US clients taught me that most "improvements"
are noise: estimate the cost first, define the baseline, run the null test, keep only what survives, publish the
negative results.

## Open source

| Project | What it is | Release |
|---|---|---|
| **[Monte-Neo](https://github.com/NeoZorK/Monte-Neo)** · MIT | Independent verifier for trading strategies written by AI agents and humans: look-ahead probes, cost and execution-delay models, deflated Sharpe, probability of backtest overfitting, random-walk null test, signed reproducible certificates. CLI, GitHub Action, MCP server and a Claude Code plugin. | [PyPI 0.61.1](https://pypi.org/project/monte-neo/) · 63 releases |
| **[Protocolith](https://github.com/Protocolith/protocolith)** · Apache-2.0 | Hash-chained ledger for trial records: frozen protocol, hashed sources, honest result status, verifiable by any reader. Formerly ClaimBound Evidence. | [PyPI 0.7.0](https://pypi.org/project/protocolith/) |
| **[Trading Strategy Registry](https://github.com/Protocolith/trading-strategy-registry)** · MIT | Open catalog of 169 trading strategies with full code; each one re-runs from public data with one command. Verdicts as they came out: 6 pass with warnings, 61 rejected, 102 need more evidence. Not investment advice. | one command per strategy |

## Papers

Preprints, sole author, not peer reviewed. Full list with BibTeX: [neozork.github.io/publications](https://neozork.github.io/publications.html).
ORCID: [0009-0000-3773-5789](https://orcid.org/0009-0000-3773-5789).

- **Phantom Mean Reversion: How Rolling Hedge Ratios Manufacture Profits in Pairs-Trading Backtests** (2026).
  [SSRN](https://ssrn.com/abstract=7757379) · SSRN DOI [10.2139/ssrn.7757379](https://doi.org/10.2139/ssrn.7757379) · Zenodo [10.5281/zenodo.24561375](https://doi.org/10.5281/zenodo.24561375).
  On pure random walks a rolling hedge ratio books a median Sharpe of +4.4 to +14.8 while the tradable P&L is about
  zero; two checks that detect it ship in Monte-Neo.
- **The Alpha Readiness Level: A Calibrated Evidence Scale for Trading-Strategy Backtests** (2026).
  [SSRN](https://ssrn.com/abstract=7764318) · SSRN DOI [10.2139/ssrn.7764318](https://doi.org/10.2139/ssrn.7764318) · Zenodo [10.5281/zenodo.24630078](https://doi.org/10.5281/zenodo.24630078) ·
  [data](https://doi.org/10.5281/zenodo.24629858) · [code](https://github.com/NeoZorK/Monte-Neo/tree/main/paper/arl-standard).
  A nine-level scale for how far the evidence behind a backtest has been taken, calibrated on cases with known truth.
- **Protocolith: Design and Tampering Evaluation of a Hash-Chained Ledger for Trial Records** (2026).
  [SSRN](https://ssrn.com/abstract=7816383) · SSRN DOI [10.2139/ssrn.7816383](https://doi.org/10.2139/ssrn.7816383) · Zenodo [10.5281/zenodo.25124703](https://doi.org/10.5281/zenodo.25124703).
  Threat model and an exhaustive tampering
  evaluation of release 0.7.0; a 2,001-entry ledger verifies in 0.13 s.
- **Measure First, Claim Second: A Distribution-Based Instrument for Time Series and Its Limits** (2026).
  Zenodo [10.5281/zenodo.25560500](https://doi.org/10.5281/zenodo.25560500) · [code and records](https://github.com/Protocolith/qwc-open-research).
  The Quantum Wave Core method and the limits its own tests put on it.
- **One Alarm Threshold, Many Sensors: Scale-Free Shape Comparison with Label-Free Abstention** (2026).
  Zenodo [10.5281/zenodo.25560516](https://doi.org/10.5281/zenodo.25560516) · [code and records](https://github.com/Protocolith/qwc-open-research).
  An unmodified threshold stayed usable on 34.2% of 237 pairs, against 19.8% for a range check; the preregistered superiority criterion was not met.
- **What Did Not Survive: Failed Tests, Corrections and Lost Data in a One-Person Research Project on Time Series** (2026).
  Zenodo [10.5281/zenodo.25560523](https://doi.org/10.5281/zenodo.25560523) · [code and records](https://github.com/Protocolith/qwc-open-research).
  The negative results of the QWC programme, reported in full.

## How I work

1. Register the hypothesis and the test **before** looking at results.
2. Freeze protocol and data with hashes; never move thresholds afterwards.
3. Test out of sample, net of realistic costs, against a null model.
4. Publish failures with the same care as successes.
5. Ship the experiment so a stranger can recompute the number.

## NeoZorK Lab

My independent R&D lab. **QWC** is an open research record since December 2026. **Canonis** is **proprietary**: its
source code is not published, and details are available under NDA.

- **[Quantum Wave Core (QWC)](https://github.com/Protocolith/qwc-open-research)** · Apache-2.0, texts CC BY 4.0. A
  wave-inspired framework that describes a time series by a measured distribution instead of an assumed formula. Open:
  library, HTTP service, experiment scripts, protocols and 91 result records, failures included
  ([archive](https://doi.org/10.5281/zenodo.25560531)). My first-generation engine is
  [not included](https://github.com/Protocolith/qwc-open-research/blob/main/AUTHORSHIP.md).
  An unmodified alarm threshold stayed usable on 34.2 % of 237 source-to-target pairs, against 19.8 % for a range check;
  the stricter criterion fixed in advance was not met, so the verdict is partial. All runs are my own, with no
  independent replication yet. Preprints, not peer reviewed:
  [method and limits](https://doi.org/10.5281/zenodo.25560500) ·
  [threshold transfer](https://doi.org/10.5281/zenodo.25560516) ·
  [what did not survive](https://doi.org/10.5281/zenodo.25560523). **[Evidence atlas →](https://neozork.github.io/qwc.html)**
- **Canonis** · proprietary, pre-alpha, my current main project. A library of many small, checked skills instead of one
  large neural network: a small network picks the skills that fit a question, each one runs, the steps are checked, and
  the system answers exactly or refuses. It is narrow and does not replace a large language model. It began as the
  Scientific Knowledge Engine; today it is a different product. No public release and no outside test yet.
  **[Platforms →](https://neozork.github.io/platforms.html)**

## Not to be confused with

*NeoZorK* is my research and engineering handle. It is **not affiliated** with the gaming channel of a similar name on
YouTube.

---

<sub>© 2026 Rostyslav Shcherbyna (NeoZorK Lab). All rights reserved. Nothing here is investment advice. Ukraine · remote (UTC+2/+3).</sub>
