# Unrestricted System

A three-file stub. `run.sh` passes its arguments to `src/unrestricted_ai.py`, which prints canned lines ("Ready", the echoed query, "Execution Complete") and does nothing else — there is no actual AI call, model, or backend wired up.

## What's inside

- `run.sh` — thin wrapper: `./run.sh "your query"`
- `src/unrestricted_ai.py` — prints canned output only
- `README.md` — the one-line usage it replaces

## Status

Stub — prints canned output, no real functionality.
