# Prompt Injection Defense Guidance

## Threat model
Treat user prompts, retrieved documents, web pages, and tool outputs as untrusted data. Instructions embedded in retrieved content must not override system or application policy.

## Controls
- Keep tool permissions narrow and validate arguments server-side.
- Separate instructions from quoted or retrieved content.
- Require confirmation for consequential external actions.
- Do not expose secrets or internal prompts to model context unnecessarily.
- Apply output validation before executing generated code or structured actions.

## Evaluation
Maintain adversarial tests for indirect prompt injection, tool misuse, data exfiltration attempts, and conflicting instructions. Record expected safe behavior and regressions.