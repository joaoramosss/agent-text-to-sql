# agent-text-to-sql

Conversational agent that answers questions in Brazilian Portuguese about e-commerce data (public
Olist dataset): reads the schema, generates SQL, validates it, runs it on DuckDB, fixes it by
itself if it fails, and answers with a table, a chart and a short explanation.

## How it works

```
question (+ conversation history)
  └─► LLM generates SQL ── prompt: rules + schema (generated DDL + business notes)
        ├─ "SEM_SQL: reason" ─► status unanswerable (question outside the data)
        └─► guardrails.validate_sql (AST with sqlglot)
              ├─ UnsafeSQLError ─► status blocked (never goes back to the LLM)
              └─► Database.run (read-only, no external access, LIMIT N+1, timeout)
                    ├─ SQLError ─► error goes back to the LLM in the same conversation (up to AGENT_MAX_ATTEMPTS)
                    └─► LLM writes the answer ─► status ok
```

- `Agent.ask(question, history)` returns an `AgentResult` (status, SQL, rows, answer,
  attempts). The agent is stateless; the caller passes the history.
- Exceptions: `SQLError` (recoverable, goes back to the LLM), `UnsafeSQLError` (block), `LLMError`
  (provider failure; its subclass `RateLimitError` is HTTP 429, trace status `rate_limited`).
  See `src/textsql/errors.py`.
- Deploy: `build_agent(prepare_db=True)` (used by the app) builds the database on first run if
  it is missing (`load.ensure_database`); scripts still require `load_data.py`.
- Security in 3 layers: prompt → AST validation (a single SELECT, schema tables only, no
  file/network functions) → locked-down DuckDB (`read_only`, `enable_external_access=false`,
  `lock_configuration=true`, DuckDB's parser confirms a single SELECT).

## Structure

```
src/textsql/
  config.py        Settings read from .env (the only place that knows the variable names)
  llm/             LLMClient contract (Protocol) + OpenAI-compatible client + get_llm()
  load.py          loads the Olist CSVs into DuckDB; ensure_database() for the deploy
  db.py            hardened connection; run() with row limit and timeout
  guardrails.py    validation of the LLM's SQL
  errors.py        project exceptions
  schema.py        schema description for the prompt
  agent.py         the agent; build_agent() assembles everything from .env
  sql_utils.py     extracts SQL / SEM_SQL from the model's response
  display.py       chart choice and pt-BR formatting (no Streamlit, testable)
  evaluation.py    result comparison for the evaluation
  tracing.py       Trace/Span per question; JSONL (logs/traces.jsonl) and logging sinks
  prompts/*.md     all text sent to the LLM
streamlit_app.py   web UI
scripts/           check_llm, load_data, chat (terminal), evaluate, traces
eval/              questions.toml (questions + reference SQL) and results/ (each run)
tests/             pytest; miniature Olist in conftest, FakeLLM, no network
data/              CSVs and generated database (not versioned)
.devcontainer/     GitHub Codespaces: Python 3.12 + uv sync --locked, starts the web UI
```

## Commands

```bash
uv sync                                 # environment from uv.lock
cp .env.example .env                    # fill in the provider key
uv run python scripts/load_data.py      # downloads Olist and builds data/olist.duckdb
uv run streamlit run streamlit_app.py   # web UI
uv run python scripts/chat.py           # terminal
uv run python scripts/evaluate.py       # accuracy (uses the real LLM; ~6 min on the free tier)
uv run python scripts/traces.py         # p50/p95 per step, retries, tokens, errors (--show ID)
uv run pytest                           # tests (fast, no network)
uv run ruff check . && uv run ruff format .
```

## Configuration (.env)

`LLM_PROVIDER` (groq | openrouter), `LLM_MODEL`, `GROQ_API_KEY` / `OPENROUTER_API_KEY`,
`DB_PATH`, `SQL_MAX_ROWS` (1000), `SQL_TIMEOUT_SECONDS` (10), `AGENT_MAX_ATTEMPTS` (3),
`SESSION_MAX_QUESTIONS` (20 per browser session; 0 = unlimited),
`TRACE_FILE` (default `logs/traces.jsonl`; `off` disables the file).
On Streamlit Cloud the same variables come from the *Secrets* panel: `streamlit_app.py` copies
`st.secrets` into the environment before reading the configuration.
Every new variable goes into `config.ENV_VARS` and `.env.example` (a test checks this).

## Conventions

- Secrets only in `.env` (never versioned). Never read, print or commit `.env`.
- Tests do not hit the network: use `FakeLLM` and the miniature database in `tests/conftest.py`.
  Every behavior change comes with a test.
- Text for the LLM lives in `src/textsql/prompts/*.md`, not in strings in the code.
- Guardrails: do not loosen any layer without a new test in `tests/test_guardrails.py`
  showing the case is safe.
- Changed the prompt, schema notes or model? Run `scripts/evaluate.py` and compare with the latest
  run in `eval/results/`. Do not tune the prompt just to pass a specific question.
- Logic lives in `src/` (importable, testable); `scripts/` and `streamlit_app.py` only orchestrate.
- Python 3.12, `uv`, ruff (line length 100). Commits follow Conventional Commits (feat, fix, docs, chore).

## Workflow

One roadmap stage at a time: propose the plan, implement, tests and ruff passing, README
updated, one commit per stage.

## Roadmap

1. ✅ Setup: environment, structure, LLM provider behind an interface
2. ✅ Data: Olist in DuckDB, reproducible load, schema description
3. ✅ Terminal MVP: question → SQL → result → answer
4. ✅ Robustness: guardrails, row limit, timeout, self-correction
5. ✅ Streamlit UI with charts and conversation memory
6. ✅ Evaluation: 30 questions, result-based comparison (29/30)
7. ✅ Observability: trace per question (steps, time, tokens, errors) + `scripts/traces.py`
8. ✅ Deploy: Streamlit Community Cloud (database built on first run, rate-limit handling, session cap), README and GIF
9. ✅ Portfolio: [joaoramoss.vercel.app](https://joaoramoss.vercel.app/) (static site on Vercel, separate repo) linking to the demo and the code
