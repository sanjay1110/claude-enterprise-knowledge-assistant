# Cost & Performance Summary

Pricing below reflects published Claude API per-token rates as of August 2026. Token/latency figures are modeled estimates for a mid-size enterprise deployment (assumed traffic mix: 70% simple queries, 25% complex/reasoning queries, 5% escalation queries) and should be replaced with measured production numbers once the assistant is live — see the Performance Monitoring section of the [design review](./design-review.md) for what to instrument.

## Model Tier Pricing & Targets

| Tier | Model | Input | Output | Cache Write (5m / 1h) | Cache Read | Target p50 latency (first token) | Used for |
|---|---|---|---|---|---|---|---|
| Fast | Claude Haiku 4.5 | $1 / MTok | $5 / MTok | $1.25 / $2 | $0.10 / MTok | < 1.0s | Simple, well-grounded lookups; query classification |
| Primary | Claude Sonnet 5 | $2 / MTok | $10 / MTok | $2.50 / $4 | $0.20 / MTok | < 2.5s | Default reasoning tier; most tool-using queries |
| Escalation | Claude Opus 5 | $5 / MTok | $25 / MTok | $6.25 / $10 | $0.50 / MTok | < 5.0s | Complex, multi-step, or low-confidence queries only |

*MTok = per 1,000,000 tokens. Batch API (non-interactive workloads only, e.g. nightly re-index summaries, offline evals) gets a flat 50% discount on input and output across all tiers.*

## Estimated Cost per 1,000 Queries (Modeled)

Assumes a ~3,000-token cached system prompt + tool schema block (read on nearly every call), plus tier-typical non-cached input (conversation + retrieved excerpt) and output (including any thinking tokens).

| Tier | Share of traffic | Est. cost per 1,000 queries — with caching | Est. cost per 1,000 queries — without caching | Cache savings |
|---|---|---|---|---|
| Haiku (simple) | 70% | ~$2.30 | ~$5.00 | ~54% |
| Sonnet (complex) | 25% | ~$15.60 | ~$21.00 | ~26% |
| Opus (escalation) | 5% | ~$61.50 | ~$76.50 | ~20% |
| **Blended average** | 100% | **~$8.59 / 1,000 queries** | **~$12.58 / 1,000 queries** | **~32%** |

At 500,000 employee queries/month, the blended, cached estimate is roughly **$4,300/month** in model spend, versus roughly $6,300/month without caching — before accounting for the query router's own (small, Haiku-tier) cost. These are unit-economics estimates, not a substitute for measured billing data; the cache-hit-rate and tokens-per-query dashboards described below are what convert this from an estimate into a tracked number.

## Key Metrics to Monitor

| Category | Metric | Why it matters |
|---|---|---|
| Latency | Time-to-first-token, total response time (split by simple/complex) | User-facing responsiveness; regressions here directly hurt adoption |
| Quality | Retrieval grounding rate (% of answers citing a source) | Detects the assistant answering from unguided model knowledge instead of internal data |
| Quality | Sampled accuracy score (human or LLM-graded) | Tracks correctness drift after prompt, tool, or model changes |
| Quality | User thumbs-up/down rate | Direct signal from the people the assistant serves |
| Cost | Cache hit rate (`cache_read_input_tokens` ÷ total input tokens) | Falling hit rate usually means an unintended prompt/tool-schema change |
| Cost | Tokens per query (input / output / thinking, by tier) | Primary driver of spend; catches runaway reasoning or verbose outputs |
| Cost | Model-tier routing mix (% Haiku / Sonnet / Opus) | Confirms the router is actually containing cost, not silently escalating everything |
| Reliability | Tool call error rate, tool latency | Internal system outages or schema mismatches surface here first |
| Governance | Per-user query volume, spend alerts | Catches runaway clients or prompt-injection-driven tool loops early |
