# LLM Evaluation Dataset Guidance

## Dataset design
Build a versioned set of representative tasks covering normal usage, edge cases, refusals, tool calls, retrieval grounding, and adversarial inputs.

## Quality controls
- Remove personal data and secrets.
- Keep prompts, expected properties, and scoring rubric separate.
- Include source-grounded questions with verifiable references.
- Track model, prompt, retrieval, and tool versions for every run.

## Metrics
Measure task success, factuality/groundedness, refusal correctness, tool-call accuracy, latency, and cost. Review qualitative failures; a single aggregate score can hide regressions.

## Release gate
Compare candidate results with a baseline and block releases on critical safety or correctness regressions.