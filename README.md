# Claude Solution Architecture Review — Enterprise Knowledge Assistant

Design review submitted for Module 2 (The Anthropic Claude Platform) assessment: designing a production-ready, enterprise AI knowledge assistant on the Anthropic Claude platform.

## Contents

- [`docs/design-review.md`](./docs/design-review.md) — the design review document. Covers solution overview, Messages API usage, tool integration strategy, extended/adaptive reasoning, prompt caching strategy, performance monitoring, and cost optimization.
- [`docs/diagrams/architecture.mmd`](./docs/diagrams/architecture.mmd) / [`docs/diagrams/architecture.png`](./docs/diagrams/architecture.png) — architecture diagram of the assistant, its tools, and its data sources (Mermaid source + rendered image).
- [`docs/architectural-rationale.md`](./docs/architectural-rationale.md) — a short rationale for each major architectural decision.
- [`docs/cost-performance-summary.md`](./docs/cost-performance-summary.md) — cost and performance summary table, including modeled per-query cost with and without prompt caching, and the key production metrics to monitor.

## Scenario

An enterprise organization needs an AI-powered knowledge assistant that answers employee questions, retrieves information from internal systems (HR policies, IT ticketing, internal wiki), handles multi-step reasoning where needed, minimizes operational cost, and scales to a large employee base. This repo documents the proposed architecture and the reasoning behind each design decision.

## Publishing this repo

To submit this as the required public GitHub repository:

```bash
cd claude-enterprise-knowledge-assistant
git init
git add .
git commit -m "Add Claude enterprise knowledge assistant design review"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then set the repository visibility to **Public** in GitHub's repo settings before submitting the link.
