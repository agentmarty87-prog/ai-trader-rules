# ai-trader-rules

Open rulebook for the [@defi_dude](https://x.com/defi_dude) public AI-trader experiment on Hyperliquid.

> Status: **placeholder, repo bootstrapped 2026-05-09.**
> Trader launches in W4 of the [@defi_dude](https://x.com/defi_dude) relaunch plan (target late May 2026).
> This file will be replaced with actual `RULES.md`, `STRATEGIES.md`, `KILL-SWITCH.md`, `CHANGELOG.md` when the AI-trader goes live.

## What this repo is for

The AI-trader is a public, deliberately-public experiment: $100 deposit on Hyperliquid, run by an automated trading agent, with **all rules published in this repository**. Any change to risk parameters, strategy logic, or kill-switch triggers gets committed here first — then announced. No silent edits.

This is the differentiator: most public AI-trader experiments hide their rules or change them mid-flight. This one doesn't.

## Why "open rulebook"

- Defends against accusations of mid-flight goalpost-moving (git history is the alibi)
- Forces discipline: writing rules down makes shortcuts visible
- Generates content: every rule change is a tweet thread with a commit link
- Builds trust faster than "trust me bro" framing

## What will be in here (W4)

- **`RULES.md`** — hard risk parameters: max leverage (3x), position sizing (30% of deposit), mandatory stop-loss (-3%), allowed assets (BTC/ETH/SOL only), max trades per week (3)
- **`STRATEGIES.md`** — three entry strategies: news-reactive mean reversion, range trading on 4H, funding rate extreme reversal
- **`KILL-SWITCH.md`** — triggers (daily loss > 10%, anomalous behavior, manual `/kill` via Telegram) and shutdown procedure
- **`CHANGELOG.md`** — every rule revision with reasoning

## Where the trader runs

Hyperliquid mainnet. Wallet address and master account will be linked once trader launches (privacy buffered via CEX hop, separate from owner's main wallet).

## Status & timeline

- 2026-05-09: repo bootstrapped (this README)
- W4 (target 2026-05-25 to 2026-05-31): rulebook content + first trade
- Quarterly: rule reviews + comparison vs Alpha Arena LLM benchmarks

---

Not financial advice. This is an educational experiment.
