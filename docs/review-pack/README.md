# Alfred Review Pack

## Project pitch

Alfred is a lightweight local coding agent harness for repository-grounded engineering tasks. It wraps a model with workspace context, explicit tools, state tracking, memory, run artifacts, and benchmark evidence.

## Architecture map

- `alfred.cli` wires configuration, provider clients, workspace context, and the runtime.
- `alfred.runtime.Pico` coordinates the agent control surface.
- `alfred.context_manager` builds bounded model context from prefix, memory, history, and the current request.
- `alfred.tools` defines the explicit tool allowlist used by the runtime.
- `alfred.run_store` writes per-run artifacts for review and replay.

## Benchmark evidence

Benchmark runs should preserve reproducibility metadata, task rows, summary counts, and failure categories so reviewers can distinguish runtime regressions from task or provider failures.

## Sample run artifact list

- `.alfred/runs/<run_id>/task_state.json`
- `.alfred/runs/<run_id>/trace.jsonl`
- `.alfred/runs/<run_id>/report.json`
