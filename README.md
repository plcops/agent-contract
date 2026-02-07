# agent-contract

Versioned contract for PlcOps agents and the platform.

This repo defines:
- Job model and payloads (`Job`, `JobType`, `JobResult`, `JobProgress`)
- Agent registration/heartbeat and pull-based job execution
- Artifact descriptors and references

## Design principles
- **Contract-first**: implementations can change; contract stays stable.
- **Pull-based agents**: agents poll/pull jobs, execute, report results.
- **Append-only schema evolution**: add fields, never change semantics of existing fields.

## Versioning
- Current API: `plcops.agent.v1`
- Only backward-compatible changes are allowed within `v1`.
- Breaking changes require a new package version (e.g. `v2`).

See `docs/versioning.md`.
