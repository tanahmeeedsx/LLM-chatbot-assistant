# LLM Streaming Error Handling

## Design
Treat a streamed response as an incremental operation with explicit start, token, completion, cancellation, and error states.

## Controls
- Set connection and total response deadlines.
- Detect provider disconnects and malformed event frames.
- Propagate client cancellation to upstream requests where possible.
- Avoid reporting success until the provider signals completion.
- Keep partial output clearly distinguishable from a completed answer.

## Tests
Simulate disconnects before first token, mid-stream, and after completion; verify resource cleanup and user-safe retry behavior.