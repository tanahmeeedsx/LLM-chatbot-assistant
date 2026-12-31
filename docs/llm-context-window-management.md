# LLM Context Window Management

## Goals
Keep prompts within model limits while preserving the most relevant context.

## Strategy
- Estimate tokens before sending requests.
- Reserve capacity for system instructions and model output.
- Rank and trim retrieved passages by relevance and authorization.
- Summarize long conversation history with provenance and uncertainty.
- Avoid silently dropping safety or task constraints.

## Validation
Test long conversations, large retrieved documents, multilingual inputs, and boundary token counts. Measure answer quality and latency as context is reduced.