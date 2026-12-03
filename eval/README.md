# Midstone 8 evaluation and Langfuse traces

The evaluation runner invokes the existing SQL, RAG, and Research Agent implementations. Every case runs under a Langfuse Cloud root observation. The runner stores a trace ID only after Langfuse returns that trace with the expected case ID and component metadata; if tracing or delivery fails, it records the failure and leaves the evaluation incomplete.

## Requirements and setup

This project uses Python 3.10. Install the pinned-compatible dependencies from the project root:

```powershell
python -m pip install -r requirements.txt
```

The compatible Langfuse line is Python SDK v4 (`langfuse>=4.18,<5`). The current v5 SDK requires Python 3.11 or later. This runner uses the v4 observations API: `get_client()`, `start_as_current_observation()`, SDK-generated trace IDs, `flush()`, and `api.observations.get_many()`.

Create a Langfuse Cloud project and project API keys. Add them to the existing local `.env` (do not commit that file):

```dotenv
LANGFUSE_PUBLIC_KEY=
LANGFUSE_SECRET_KEY=
LANGFUSE_HOST=https://cloud.langfuse.com
```

For a US-region project, set `LANGFUSE_HOST=https://us.cloud.langfuse.com`. The runner maps this requested variable to the SDK's `LANGFUSE_BASE_URL` in the process environment; it does not edit `.env`.

The runner checks credentials and authenticates with Langfuse before invoking an assistant. If credentials are missing or authentication fails, it stops without running cases. Keep key values private; do not paste them into chat, issue trackers, or command lines.

## Run evaluations

Run one case first to confirm assistant execution, trace creation, and Cloud read-back:

```powershell
python -m eval.eval_runner --smoke-test
```

The smoke test executes the first real case in `eval/test_set.json` and writes that case to `eval/results.json`. The trace must be visible in the configured project with the same ID as the result entry.

Run a component or the full suite:

```powershell
python -m eval.eval_runner --part sql
python -m eval.eval_runner --part rag
python -m eval.eval_runner --part agent
python -m eval.eval_runner
```

Resume the remaining or trace-unverified cases:

```powershell
python -m eval.eval_runner --resume
```

`--resume` re-reads each saved trace from Langfuse and skips it only when the ID, case ID, component metadata, and root observation all match. Existing results without a verified trace are rerun. Use `--rerun` with `--resume` to rerun selected cases. Each completed case is flushed, read back from Cloud, and written atomically to results.

For alternate paths:

```powershell
python -m eval.eval_runner --out eval/results-smoke.json --smoke-test
```

## Observability details

- The root observation includes the case ID, component, model, input question/task, actual assistant output, latency, and available token usage.
- SQL and RAG `LLMClient.chat()` calls create nested generation observations only when an evaluation root is active.
- Research Agent LangChain model and judge calls use Langfuse's LangChain callback handler with the current root trace context. Actual SerpAPI and Wikipedia invocations are recorded as child tool observations by the existing agent call path.
- Correctness and groundedness scores are attached to the real case trace.
- A trace ID is considered verified only after `flush()` and a Cloud observations read confirms its root and case metadata.
- Tracing delivery failure leaves `trace_id` null, records `trace_error`, and sets `evaluation_complete` to false. A locally generated ID is never treated as a delivered Cloud trace.

To inspect a trace, open the `trace_url` saved next to the verified `trace_id`, or search the Langfuse project for the case ID in trace metadata. Confirm the component and output before using a run as an assignment result.

## Tests and limitations

Run only the mocked tracing and runner tests with:

```powershell
python -m pytest -q tests/test_eval_runner.py
```

The unit tests mock SDK observations and do not produce Cloud traces or real evaluation outputs. The `--smoke-test` is the controlled real trace verification command. SDK v4.18 is the highest compatible major available to this Python 3.10 installation; upgrading to SDK v5 requires upgrading Python to 3.11+ and adjusting this dependency range. Provider token counts remain unavailable when a model endpoint omits usage metadata.
