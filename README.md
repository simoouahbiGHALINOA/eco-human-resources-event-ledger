# eco-human-resources-event-ledger

A durable event-ledger service using append-only records and deterministic integrity verification.

## Domain

This repository implements people operations behavior around employees and workplace-event records.

## Run

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -e '.[dev]'
.venv\Scripts\python -m eco_human_resources_event_ledger
```

## Architecture

- SQLite persistence
- Explicit domain validation
- Deterministic integrity or ranking logic
- CLI entry point
- Unit tests
- GitHub Actions CI

## Tests

```powershell
.venv\Scripts\python -m unittest discover -s tests -v
ruff check .
```

## Scope

The local service is complete for offline use. External integrations, distributed coordination, and production hosting are deliberately out of scope.
