# LLM Tool Call Validation Guide

## Principle
Model-generated tool arguments are untrusted input. The application—not the model—owns authorization and validation.

## Controls
- Allow-list tool names and schemas.
- Validate types, ranges, enums, and required fields.
- Derive user identity and permissions from the authenticated session.
- Enforce timeouts, rate limits, and idempotency for side-effecting tools.
- Require user confirmation for consequential external actions.
- Record tool outcome and correlation ID without logging secrets.

## Tests
Cover malformed arguments, unauthorized resource IDs, repeated calls, timeouts, and prompt-injection attempts.