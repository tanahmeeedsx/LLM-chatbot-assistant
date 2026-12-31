# LLM Rate Limiting and Queueing

## Goals
Protect provider quotas and application capacity while keeping latency bounded.

## Controls
- Apply per-user and global request limits.
- Bound queue length and maximum wait time.
- Use concurrency limits per provider/model.
- Respect provider retry-after hints for rate limits.
- Apply backpressure rather than accepting unlimited work.
- Return a clear retryable response when capacity is exhausted.

## Observability
Track queue depth, wait time, active requests, rejected requests, provider 429s, and token throughput.

## Tests
Simulate bursts, slow provider responses, quota exhaustion, and worker restarts. Confirm memory remains bounded and users receive predictable errors.