# agent-text-to-sql

Conversational agent that answers natural-language questions about e-commerce data (Olist dataset):
question → reads the schema → generates SQL → runs it on DuckDB → fixes the query by itself if it
fails → answers with a table/chart and a short explanation.

The agent talks to users in Brazilian Portuguese (prompts, answers and UI), since the dataset comes
from a Brazilian marketplace; this documentation is in English.

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://olist-text-to-sql.streamlit.app/)

**Live demo: [olist-text-to-sql.streamlit.app](https://olist-text-to-sql.streamlit.app/)**
— free tier: ~3 questions per minute shared by all visitors, 20 per session. If the app has been
idle it may ask to be woken up, which takes about a minute.

More projects in the author's portfolio: [joaoramoss.vercel.app](https://joaoramoss.vercel.app/).

![Demo: ranking question with bar chart, follow-up question "e em 2018?" and the SQL/steps panel](docs/demo.gif)

From the terminal:

```
$ uv run python scripts/chat.py "Qual o tempo médio de entrega em dias?"
# "What is the average delivery time in days?"

SQL:
SELECT round(avg(datediff('day', order_purchase_timestamp, order_delivered_customer_date)), 2)
  AS tempo_medio_entrega_dias
FROM orders
WHERE order_status = 'delivered' AND order_delivered_customer_date IS NOT NULL

Resultado (1 linha(s)):
 tempo_medio_entrega_dias
                     12.5

Resposta: O tempo médio de entrega foi de 12,5 dias.
```

## Stack

- Python 3.12, managed with [uv](https://docs.astral.sh/uv/)
- DuckDB (embedded analytical database)
- LLM through an OpenAI-compatible API — Groq (free tier) by default, OpenRouter as an alternative
- Agent written in plain Python (no agent framework)

## Getting started

```bash
uv sync                               # creates .venv and installs everything from uv.lock
cp .env.example .env                  # fill in GROQ_API_KEY
uv run python scripts/check_llm.py    # tests the connection to the LLM
uv run python scripts/load_data.py    # downloads Olist (no Kaggle account needed) and builds data/olist.duckdb
uv run streamlit run streamlit_app.py # web UI at http://localhost:8501
uv run python scripts/chat.py         # ask from the terminal (or pass the question as an argument)
uv run python scripts/evaluate.py     # measures accuracy (eval/questions.toml -> eval/results/)
uv run python scripts/traces.py       # latency per step, retries, tokens and errors (logs/traces.jsonl)
uv run pytest                         # tests
uv run ruff check .                   # lint
```

Or open it in **GitHub Codespaces** (*Code → Codespaces*): the dev container installs Python 3.12
and every dependency from `uv.lock`, then starts the web UI; the database is built on first run.
Add `GROQ_API_KEY` as a [Codespaces secret](https://github.com/settings/codespaces) (it becomes
an environment variable) instead of writing it into a file. The forwarded port stays private to
your GitHub account unless you change its visibility.

## Deployment

The demo runs on [Streamlit Community Cloud](https://streamlit.io/cloud) (free tier), deployed
straight from this repository: every push to `main` redeploys the app.

- **Dependencies**: the platform installs from `uv.lock` on Python 3.12, so the deployed app
  uses exactly the same versions as local development.
- **Secrets**: `GROQ_API_KEY` (and any other `.env` variable) goes in the app's *Secrets*
  panel, in TOML format. `streamlit_app.py` copies those secrets into environment variables, so
  `config.py` stays the single, Streamlit-agnostic place that reads configuration.
- **Database**: the host's disk starts empty after every restart. The first session builds
  `data/olist.duckdb` (download from Kaggle + load, under a minute) behind a lock, writing to a
  temporary file that is only renamed when complete; later sessions reuse it.
- **LLM quota**: the Groq free tier allows ~3 questions per minute, shared by every visitor.
  Each browser session is capped at `SESSION_MAX_QUESTIONS` questions (default 20), and an HTTP
  429 from the provider becomes a "wait about a minute" notice instead of a generic error.
- **Traces**: `logs/traces.jsonl` does not survive restarts, but the one-line-per-question log
  stays available in the platform's logs.

To deploy your own copy: fork the repo, create an app at
[share.streamlit.io](https://share.streamlit.io) pointing to `streamlit_app.py`, and paste
`GROQ_API_KEY = "..."` into *Advanced settings → Secrets*.

## Project structure

```
src/textsql/        agent code
  config.py         reads and validates .env
  llm/              LLM interface (switching providers = changing LLM_PROVIDER in .env)
  load.py           loads the Olist CSVs into DuckDB
  db.py             hardened connection (read-only, no external access), row limit and timeout
  guardrails.py     validates the LLM's SQL through its AST (sqlglot) before running it
  errors.py         exceptions: recoverable (sent back to the LLM) vs. blocked vs. provider failure
  schema.py         schema description for the prompt (generated DDL + business notes)
  agent.py          question -> SQL -> validation -> execution -> answer, with self-correction
  sql_utils.py      extracts the SQL from the model's response
  display.py        picks the chart from the shape of the result; pt-BR formatting
  evaluation.py     compares the agent's result with the result of a reference SQL
  tracing.py        trace/span for each question; sinks: JSONL and log
  prompts/          text sent to the LLM (.md), loaded by load_prompt()
streamlit_app.py    web UI: chat, chart, table and SQL for each answer
eval/               evaluation questions with reference SQL, and the results of each run
scripts/            command-line utilities
tests/              pytest (uses a miniature Olist; tests against the real database skip if it is missing)
data/               dataset and database (not versioned)
docs/               demo GIF
.devcontainer/      GitHub Codespaces setup (Python 3.12, uv sync --locked)
```

## Architecture and trade-offs

### Agent flow

```
question ─► LLM generates SQL ─► guardrails ─► DuckDB (limit + timeout) ─► LLM writes the answer
                ▲                    │  │                 │
                └── recoverable error (syntax, unknown column, timeout): up to 3 attempts
                                        └─► security block: stops immediately, no retry
```

`Agent.ask()` returns an `AgentResult` with a `status`:
`ok` | `unanswerable` (the model replied `SEM_SQL:`) | `blocked` | `failed` (ran out of attempts),
plus the history of attempts (`attempts`).

### Evaluation

30 questions in `eval/questions.toml` (counting, aggregation, ranking, time-based, schema traps
and 3 requests that must be refused), each with a hand-checked reference SQL. The script compares
the **result** of the agent's SQL with the reference result, not the SQL text
(*execution accuracy*): column names are ignored, extra columns are accepted, row order only
matters when the question asks for it, and there is a 0.1% numeric tolerance.

| Run | Change | Accuracy |
|---|---|---|
| 1 | — | 26/30 (87%) |
| 2 | schema notes: purchase date for time periods; `delivered` filter only for sales/revenue; alternative reference where "sold" is ambiguous | 28/30 (93%) |
| 3 | alternative reference for "delivered in each year" (purchase year or delivery year) | **29/30 (97%)** |

Model `openai/gpt-oss-120b` (Groq), all correct on the first attempt, average latency ~1 s per SQL.
Remaining error: for "total amount paid by payment type" the agent filters delivered orders even
though the question does not ask for it. Full reports in `eval/results/`.

Limitations: 30 questions are too few to tell similar models apart; the same set guided the prompt
tuning (ideally there would be a separate, test-only set); the self-correction loop was not
triggered in these runs, so it is covered by unit tests, not by this metric.

### Observability

Each question produces a **trace** with one **span** per step (`generate_sql`, `validate`,
`execute`, `answer`; the first three repeat on every attempt). Each span records duration,
attempt, input, output, tokens and error. The system prompt (~5k characters) is not repeated in
every trace: a hash (`prompt_version`) is stored instead, telling which prompt version produced
each answer.

- `logs/traces.jsonl`: one trace per line (not versioned; `TRACE_FILE=off` disables it).
- `textsql` logger (INFO): one line per question, visible in the console and in the hosting logs.
- UI: the "SQL e etapas" (SQL and steps) expander shows the timeline; terminal: time and token summary.
- `scripts/traces.py`: p50/p95 per step, retry rate, tokens and most common errors.

A failure while writing a trace never takes the agent down; an LLM failure mid-question also
produces a trace (`status=llm_error`, or `rate_limited` when the provider's quota runs out). Same trace/span model as OpenTelemetry, with no external
dependency.

Real measurements (gpt-oss-120b on Groq): generating SQL ~1.4 s (p50), validating ~12 ms,
executing ~50 ms, writing the answer ~1.1 s; ~2.6k tokens per question. With the free tier's
limit of 8k tokens/minute, the demo handles ~3 questions per minute.

### Conversation memory

The agent is stateless: the caller passes the history (`agent.ask(question, history)`).
The last 3 successfully answered questions go into the prompt as question → SQL pairs, which
enables follow-ups such as "e em 2018?" ("and in 2018?"). Being stateless, a single cached agent
serves every Streamlit session; each session's history lives in `st.session_state`.

### User interface

| Result | Display |
|---|---|
| 1 row | highlighted numbers (`st.metric`), Brazilian number format |
| time + number | line chart (a single Y axis; the first measure) |
| category + number (up to 30 rows) | horizontal bars in SQL order |
| anything else | table only |

The table and the SQL (including failed attempts) are always available for every answer.

### Layered security

| Layer | What it does | Why it is not enough on its own |
|---|---|---|
| Prompt | asks for `SELECT` only; provides the `SEM_SQL:` output for out-of-scope requests | the model may disobey or be manipulated |
| `guardrails.py` (AST) | a single read statement; no DML/DDL anywhere in the tree (not even in a CTE); only schema tables; no file/network/environment functions | another parser may disagree with DuckDB; a function denylist is never complete |
| `db.py` (engine) | `read_only`, `enable_external_access=false`, `lock_configuration=true`; DuckDB's own parser confirms a single `SELECT` | `read_only` still allows `CREATE TEMP TABLE`, hence the AST check |

Limits: `SQL_MAX_ROWS` (default 1000, detected with `LIMIT N+1`), `SQL_TIMEOUT_SECONDS`
(default 10, via `interrupt()`), `AGENT_MAX_ATTEMPTS` (default 3), `SESSION_MAX_QUESTIONS`
(default 20 per browser session; 0 = unlimited).
