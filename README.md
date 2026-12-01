# CoalesceDB

**A local-first database app for teams that can't send their data to the cloud.**

CoalesceDB lets people manage SQLite databases, ask questions in plain English, and build databases from PDFs and spreadsheets. A small language model writes the SQL, and it runs entirely on the user's own machine or the organization's own server. It's designed for regulated settings such as clinics and law firms, where patient or client data must never leave the building.

> **Status: in active development.** The security core and the database engine are built and tested (milestones 1–5 of 24). The user interface and the AI features come next. See [Roadmap](#roadmap).

---

## Why

Plain-English database tools usually send your data to a cloud AI. For a hospital, a law firm or anyone under data-protection rules, that's often a non-starter. CoalesceDB keeps everything local, and it treats the AI as a helper that is never trusted: every query it suggests goes through the same checks as a query typed by a stranger.

## Design principles

- **The AI is untrusted.** Its output is treated like input from a stranger. It never decides permissions and never runs anything unchecked.
- **Security is layered.** Every query, typed by a person or written by the model, passes:

  ```text
  authentication → per-database role → SQL allowlist (sqlglot) → SQLite authorizer → read-only connection for viewers
  ```

  No single layer failing is enough to cause damage.
- **Allowlist, not denylist.** A statement runs only if every part of it is explicitly permitted. Anything unknown is rejected.
- **Humans confirm writes.** Any write the model proposes is shown for review first. Destructive changes need a typed confirmation and trigger an automatic backup.
- **Numbers come from code, words come from the model.** Statistics are computed in Python; the model only explains results that were already calculated.
- **AI is optional.** Almost everything works with AI switched off, including a visual query builder for people who don't write SQL.
- **No cloud.** Desktop mode listens only on `127.0.0.1`. Server mode serves an organization's own network over HTTPS. There's no telemetry.

## What works today (M1–M5)

- **Accounts and roles:** Argon2id password hashing, sign-in, and per-database roles (viewer / editor / admin, plus superadmin).
- **Database registry:** create, rename and delete SQLite databases safely, with path checks so names can't escape the data folder.
- **Role-scoped connections:** a SQLite authorizer callback enforces each role at the engine level, and viewers get read-only connections.
- **SQL guard:** a sqlglot-based allowlist that parses every statement and rejects anything not explicitly allowed (multiple statements, dangerous functions, system tables and more).
- **Executor:** the single path every query goes through: role check → guard → authorizer → run. It includes busy-database retries, confirmation for destructive writes, and atomic batch changes.
- **Backups:** automatic snapshots before destructive operations, with list and restore, exclusive locks during maintenance, and pruning.
- **Tracing:** structured logs that never record passwords, document text or query results.
- **Tests:** 450+ automated tests, including a dedicated `tests/security/` suite. Each milestone's tests are written first, committed failing, and then made to pass.

## Roadmap

| Stage | Milestones | What it adds |
|---|---|---|
| ✅ Core | M1–M5 | Config, auth, registry, authorizer, SQL guard, executor, backups |
| Next | M6, M22 | Desktop UI (NiceGUI): login, Write-SQL mode, admin page, then a no-code query builder |
| AI | M7, M10, M15 | Local model via Ollama: plain English → SQL, model evaluations, a startup benchmark that picks the model size the machine can run |
| Import / export | M8, M9, M13, M14 | Spreadsheet and PDF import, CSV/XLSX export, SQL dump import from PostgreSQL/MySQL |
| Analytics | M16–M19 | Charts, profiling, regression and clustering, forecasting, plain-English explanations |
| Teams | M24 | Server mode: one machine in the organization's network serves the app to client machines over HTTPS |
| Ship | M11, M12 | Packaged desktop app (PyInstaller), CI, Docker |

## Getting started (development)

Requires **Python 3.11 or 3.12**.

```bash
git clone https://github.com/danieltareksz/coalescedb.git
cd coalescedb
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
pip install -e .

pytest            # run the test suite
ruff check .      # lint
```

There is no app to launch yet; the UI arrives in M6.

## Project layout

```text
src/coalescedb/
├── auth/            accounts, password hashing, sessions
├── db/              registry, connections + authorizer, executor, backups, locks, introspection
├── security/        SQL guard (allowlist) and policy
├── observability/   tracing
├── config.py        settings
├── errors.py        error types
└── models.py        shared data models
tests/
├── security/        guard, authorizer, identifier and path tests
└── ...              one test file per module and milestone
docs/
├── PROJECT_SPEC.md  full specification (source of truth)
├── DESIGN.md        UI design rules
└── DECISIONS.md     decision log, per milestone
```

## How it's built

CoalesceDB is built **spec-first**. `docs/PROJECT_SPEC.md` defines every module's behaviour and security rules, and the code follows it one milestone at a time. Tests come before code, and every design choice the spec leaves open is recorded in `docs/DECISIONS.md` with its reason.

## Tech

Python · SQLite · sqlglot · argon2-cffi · pytest · ruff.
Planned: NiceGUI · Ollama (qwen2.5-coder) · pandas · scikit-learn · statsmodels · PyInstaller.

## License

MIT

## Author

**Daniel Zakhari**, creator and lead developer · [LinkedIn](https://www.linkedin.com/in/danieltareksm)
