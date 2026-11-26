# LifTT: LLM-directed feature discovery & multi-model benchmarking

**Live overview:** https://utkubarankapisiz.github.io/liftt/

LifTT is a model-agnostic platform in which an LLM runs feature discovery the way an analyst would. It reasons over past results, forms hypotheses, sources new data from a large warehouse and steers the feature-engineering search across 100K+ candidate features. Every candidate is benchmarked automatically against production models, and the whole loop runs on-premise on self-hosted models.

## How it works

1. **Read the evidence.** The agent queries a results ledger: what has been tried, what lifted which target, which hypotheses are still open.
2. **Form a hypothesis.** It picks the next data source worth testing and records its reasoning in a catalog.
3. **Source the data.** Raw warehouse tables become ready-to-run sources behind guardrails (read-only access, schema validation, live compile check). Failures return to the model with a fix-it hint so it can correct itself.
4. **Benchmark.** Lift over the production baseline on every target, three-seed retraining, paired-bootstrap confidence intervals, SHAP attribution and automatic leakage detection. Verdict: strong, weak, none or leak.
5. **Plan the next round.** The agent reads the verdicts and dashboards and goes again.

## Design principles

- **Any LLM, any target model:** OpenAI-compatible endpoint; swap the model without touching the platform.
- **Built for agents:** JSON output on every command, fix-it error hints, a queryable results ledger, markdown playbooks for strategy.
- **Closed loop:** models are self-hosted next to the warehouse; data never leaves the servers.

## About this repository

This repository holds a public overview of the architecture of an internal system. It contains no company data or code: every source, feature and target name and every number in the demos is synthetic.

Utku Baran Kapısız · [LinkedIn](https://www.linkedin.com/in/ubkapisiz) · [GitHub](https://github.com/UtkuBaranKapisiz)
