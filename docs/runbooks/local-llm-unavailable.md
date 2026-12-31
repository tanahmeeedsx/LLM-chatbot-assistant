# Local LLM Unavailable Runbook

## Scope
Troubleshoot a local Ollama-backed model that cannot be reached by the assistant. This procedure is read-only until a specific recovery action is justified.

## Symptoms
- Chat requests fail before model generation.
- The UI reports a connection or model-not-found error.
- Tool calls work but natural-language generation fails.
- Responses become unusually slow or the model process exits.

## 1. Confirm service and endpoint
```bash
systemctl status ollama --no-pager
journalctl -u ollama --since "15 minutes ago" --no-pager
curl -fsS http://127.0.0.1:11434/api/tags
```
If Ollama runs in a container, inspect that container's status and logs instead. Do not assume localhost is correct when the Streamlit app and model server run in separate containers.

## 2. Confirm model availability
```bash
ollama list
ollama ps
```
Compare the configured model name and tag with the installed model. Avoid pulling a large model until disk, memory, and network constraints are understood.

## 3. Check resource pressure
```bash
free -h
df -h
ps -eo pid,comm,%cpu,%mem --sort=-%mem | head
```
Look for memory exhaustion, insufficient disk space, GPU/runtime errors, and concurrent model loads. Review application logs for request timeouts and model initialization errors.

## 4. Check application configuration
- Confirm the model base URL is reachable from the app's runtime.
- Confirm the model identifier exactly matches the installed tag.
- Check timeout settings and ensure they reflect model startup and inference behavior.
- Do not print API keys or environment secrets into logs.

## 5. Recovery
After collecting evidence, restart only the failed local service if appropriate, then re-check its health endpoint and model list. Do not automatically delete model data or reinstall runtimes as a first response.

## 6. Verify
Send a small, non-sensitive test prompt through the same application path used by the user. Confirm response completion, acceptable latency, and that read-only tool permissions remain unchanged.

Record model tag, runtime version, resource observations, failure message, recovery action, and verification result.
