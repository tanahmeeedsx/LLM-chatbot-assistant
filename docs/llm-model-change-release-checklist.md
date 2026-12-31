# LLM Model Change Release Checklist

## Before release
- Pin provider and model identifier.
- Run the versioned quality, safety, and tool-use evaluation set.
- Compare latency, token usage, and cost with the current baseline.
- Review context-window and structured-output compatibility.
- Confirm fallback and rollback configuration.

## Rollout
Use a small canary or controlled cohort where possible. Monitor user-visible quality signals, refusal behavior, errors, and spend.

## Rollback
Restore the previous known-good model/prompt configuration and verify behavior. Record evaluation artifacts and release decision.