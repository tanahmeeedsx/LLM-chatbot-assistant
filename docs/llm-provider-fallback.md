# LLM Provider Fallback Strategy

## Goals
Maintain predictable user-facing behavior when an inference provider is unavailable or degraded.

## Design
- Put provider calls behind a common adapter interface.
- Configure connect/read timeouts and a bounded concurrency limit.
- Classify rate limits, transient server errors, timeouts, and permanent request errors separately.
- Retry only transient failures with exponential backoff and jitter.
- Use a fallback model only when its privacy, quality, latency, and cost constraints are acceptable.
- Never log API keys, prompts containing secrets, or raw personal data by default.

## Observability
Track provider, model, latency, timeout rate, rate-limit rate, fallback count, and token usage without exposing sensitive prompt content.

## Tests
Simulate provider timeout, HTTP 429, HTTP 5xx, malformed response, and fallback failure. Confirm bounded retries and a clear user-safe error.