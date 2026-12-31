# LLM Observability Metrics

## Service indicators
Track request volume, success/error rate, end-to-end latency, time to first token, output throughput, and concurrency.

## Model indicators
Track provider/model, token usage, context size, refusal rate, tool-call success, fallback count, and estimated cost.

## Privacy and cardinality
Do not put raw prompts, user IDs, or request IDs into metric labels. Redact sensitive content in logs and apply access controls to traces.

## Alerts
Alert on user-visible degradation, provider failures, runaway cost, and queue saturation. Link alerts to a runbook and owner.