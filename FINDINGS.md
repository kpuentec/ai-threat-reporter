# FINDINGS — Phase 0 Inventory and Assessment

Date: 2026-12-12. Scope: every tracked source file, config, README, migration, and
the (empty) test surface. Branch assessed: `banner-notice`.

## What this project actually is

A web form that forwards a blob of text to one Google Gemini API call and renders
the model's reply. The user pastes a log snippet or URL; the backend wraps it in a
fixed prompt, sends it to `gemini-2.0-flash` with a four-field response schema
(`threat_type`, `severity`, `impact`, `remediation`), writes the reply to Postgres,
and the React app displays it. Everything else in the repo — Supabase auth, per-user
history, a stats page, daily "credit" limits, log-file chunking, a VirusTotal module —
is CRUD scaffolding and UI around that single call. There is no detection logic, no
measurement of whether the output is right, and no test asserting anything. The one
piece of original engineering is a prompt string.

## Data flow, end to end

1. Frontend collects text (`Dashboard.jsx`) or a `.txt`/`.log` file and attaches a
   Supabase JWT (`lib/api.js`).
2. `routes/analyze.py` verifies the JWT (`auth_service.verify_token`), checks a daily
   counter (`check_credit_limit`), then calls `_run_analysis`.
3. `_run_analysis` runs `analyze_with_ai` (Gemini) and `scan_url` (VirusTotal) on a
   worker thread, inserts a row via `save_analysis`, increments `usage_tracking`.
4. For files, `log_parser` strips blanks/comments, caps lines, groups them into
   10-line chunks, and each chunk is a separate Gemini call with a 2s sleep between.
5. Results are stored and re-read by the History and Stats pages.

Original logic vs. glue: **glue almost everywhere.** FastAPI routing, asyncpg queries,
PyJWKS verification, React forms, and the Gemini SDK call are all library-supplied.
The only hand-authored decision surfaces are (a) the prompt in `ai_service.py` and
(b) the substring fallback in `_fallback_analysis` — which is wrong (see below).

## Dependencies and what they actually do

| Dependency | Work it does that the repo takes credit for |
|---|---|
| `google-genai` | The entire "AI threat analysis." The product is this call. |
| `fastapi` / `uvicorn` / `starlette` | All routing, request parsing, CORS, lifespan. |
| `asyncpg` | All persistence. The repo contributes four INSERT/SELECT strings. |
| `PyJWT` (`PyJWKClient`) | All of auth: key discovery, signature verification. |
| `pydantic` | The response shapes. |
| `requests` | The VirusTotal calls (which never run — see below). |
| `@supabase/supabase-js` | Frontend auth/session. |
| `react-router-dom`, `tailwindcss`, `lucide-react` | The UI. |

## Test coverage

Zero. No test files are tracked (`git ls-files | grep test` → nothing). Nothing is
asserted; no assertion can fail because none exists. The README's `[x] Secure auth`,
`[x] Daily credit limits` checkboxes are unbacked by any executable check.

## Git history shape

Pivot-and-dump, not coherent units. The frontend was a Python/Streamlit app
(`frontend/app.py`, `styles.css`, `components/history_table.py`) later deleted and
replaced wholesale: `11b2110 refactor frontend React+Tailwind` is +1477 lines in one
commit; `2c2bc9e frontend polish + cleanup` is +3309/−269 across 24 files mixing a
3064-line lockfile, backend edits, and deletions. `15a8111 backend rework` is +586/−158
across 13 files. These are checkpoints, not logical changes a reviewer can read. The
genuinely atomic commits are the trivial ones (LICENSE, README link, the banner).

## Diagnostic table — one row per module

Columns: **Truth** (can the output be objectively wrong, and how detected) ·
**Adversary** · **Invariant** · **Difficulty** (hardest decision encoded) ·
**Prior art**.

| Module | Truth | Adversary | Invariant | Difficulty | Prior art |
|---|---|---|---|---|---|
| `ai_service.py` (Gemini call + fallback) | **No truth value.** Severity/impact are model opinion; nothing in the repo can detect a wrong verdict. | Attacker crafts log text to steer the verdict (prompt injection) or to get a Critical finding dismissed as Low. Not handled. | Output must match the 4-field schema — enforced by the SDK, not by this code. | A prompt string. The fallback is three `if` substring checks. | Microsoft Security Copilot; every "paste log → GPT verdict" wrapper; LLM log-triage demos. |
| `_fallback_analysis` (same file) | **Objectively wrong and detectable.** `"select " in text and ("where" or "union")` flags ordinary prose; `"failed login"` flags any log that quotes the phrase. A unit test would fail it instantly — none exists. | Trivially gamed; also fires false positives on benign text. | Should never upgrade severity without evidence — violated. | Naive keyword matching. | `grep`; a Snort/Suricata rule file does this properly with context. |
| `routes/analyze.py` | Orchestration has no truth value; it returns whatever the model said. | Credit-limit bypass via races; oversized input (length check is post-decode). File path errors swallowed into per-chunk `{"error": ...}`. | Credits enforced before spend; a failed analysis should not be billed/stored. `increment_usage` runs only on success, OK; but `check_credit_limit`→`increment_usage` is check-then-act, racy. | Chunking + 2s sleep loop. Framework glue otherwise. | Any FastAPI CRUD tutorial. |
| `auth_service.py` | Verifiable: a forged/expired token must be rejected. No test proves it. | Token forgery. Mitigated by JWKS, but `verify_aud=False` and accepting both `ES256` **and** `RS256` widen the surface unnecessarily. | Only a validly signed, unexpired token yields a user id — mostly held by the library. | One `PyJWKClient` call. | Standard Supabase/JWT middleware. |
| `db_service.py` | Verifiable (does a row persist, is the count right) — untested. | Connects as the Postgres superuser role, **bypassing all RLS** (admitted in `migrations/initial_schema.sql`). SQL is parameterized, so no injection. | Per-user isolation must hold — enforced only by a `WHERE user_id = $1` the app must remember to write, not by the DB. | Four SQL strings + an upsert counter. | Any ORM; Supabase client with RLS would make the policies real. |
| `log_parser.py` | Verifiable and the **only module with a clean, testable contract** (bytes in, cleaned lines out, caps enforced, raises on empty). Still untested. | A crafted file (huge lines, binary) — size capped by line count, not bytes; a few 50MB lines pass. | `len(lines) <= MAX_FILE_LINES`; non-empty or raise. Held. | Decode + strip + slice + chunk. | `str.splitlines`. |
| `virustotal_service.py` | Would be verifiable, but **never runs**: key defaults to `""`, so `scan_url` returns `None` every time. README markets it as a feature ("soon"). | N/A (dead). When live: VT submit→poll has a race (reads stats before analysis completes), and it is called on *every* text analysis and *every* file chunk. | Should return `None` safely when unconfigured — held. | Dead code. | The VirusTotal client libraries. |
| `models/threat_model.py` | N/A (shape only). | N/A | Response fields present and typed. | Declaring four pydantic models. | pydantic docs. |
| `config.py` | N/A | Secrets via env; `FRONTEND_ORIGIN` defaults to `"*"` with `allow_credentials=True` (an invalid/unsafe CORS combo if the default is ever hit). | Required keys present at boot (`_require` fails fast — a genuinely good habit). | `os.getenv` + cast. | 12-factor boilerplate. |
| `schema.sql` / `migrations/` | N/A | RLS enabled but **decorative** — the backend bypasses it. | FK integrity; `UNIQUE(user_id, date)`. Sound. | Standard DDL; the migration's `SECURITY DEFINER SET search_path` fix is the one real hardening touch. | Any Postgres schema. |
| `frontend/*` (Dashboard, History, Stats, Login, Register, components) | N/A (presentation). | XSS surface is low (React escaping); no client-side secret beyond the anon key, which is expected public. | Routes behind `ProtectedRoute`; display-only. | Inline-styled React forms; Stats recomputes counts client-side from `getHistory(200)`. | Any React dashboard template. |
| `main.py` | N/A | CORS as above. | Lifespan opens/closes the pool. | FastAPI bootstrap. | FastAPI docs. |

## Load-bearing vs. decorative

**Load-bearing (the product):** the Gemini call in `ai_service.py` and the prompt.
Remove it and nothing remains.

**Decorative:** auth, per-user history, the Stats page, daily "credit" limits, the
`usage_tracking` table, the VirusTotal module (dead), RLS policies (bypassed by the
backend role), and `get_total_analyses_count` — whose own comment calls it "the public
stats/resume metric," i.e. a number on a page to look busy. All of this is the
dashboard/auth/history/counter pattern the brief flags as decorative, and it is here
too.

## Security problems in a "security" product

- **Logs are shipped and stored in cleartext.** Whatever the user pastes — which in
  this domain routinely contains credentials, tokens, internal IPs, PII — is sent to
  Google and written verbatim to `analyses.input_text`. No redaction, no opt-in. A
  threat reporter that is itself a data-exfiltration path.
- **RLS is theater.** Policies exist and are disabled in practice by the superuser
  connection string; isolation depends on the app remembering `WHERE user_id`.
- **The fallback lies by shape.** On a Gemini outage, three substring checks return
  the *same* response shape as the model, so a caller cannot tell a real verdict from
  a guess — and the guess mislabels this very README as SQL Injection / Critical.
- **CORS default** `"*"` with credentials; **JWT** accepts RS256 and skips audience.

## The interview question it cannot survive

> "Your tool tells me this log is a High-severity brute-force attack. How do you know
> that's correct, and what's your false-positive rate?"

Honest answer the code forces: *We don't know, and there is no rate.* The severity is
whatever `gemini-2.0-flash` emitted at temperature 0.2 for a fixed prompt. There is no
ground-truth corpus, no evaluation, no test, and no way for the program to be measured
wrong — so it can never be shown right. If Gemini is unavailable, the answer comes from
three `if` statements that would flag this document's prose as an attack. The project
cannot produce a single number defending its own accuracy.

A second question it cannot survive: *"What did you build versus what did the API and
libraries build?"* — answer: a prompt and some CRUD glue.

## Salvage list (stingy)

- `LICENSE` (MIT) — keep.
- `.gitignore` hygiene and the `_require`-fail-fast config habit — keep the *habit*,
  not the Python.
- The clean, contract-shaped design of `log_parser.py` as a *model* for how a unit
  should look (small, deterministic, testable) — reference, not code to port.

Everything else does not transfer: Phase 1 is TypeScript, a local CLI/proxy, no web
server, no database, no auth, no LLM — orthogonal to this entire Python/React/Supabase
stack. There is no byte-transparency test, no corpus, no scorer to reuse because none
exists.

## Recommendation

**Delete and rebuild.** The salvageable set is a license file and two good habits.
The current codebase is a thin wrapper whose single feature has no truth value and no
measurement, built in a language and architecture the Phase 1 target does not use.
Extending it would mean carrying decorative auth/history/stats and a stack that shares
nothing with an MCP recording proxy. Starting clean is cheaper than porting, and it is
the only path that lets the rebuild lead with measured numbers the way the brief
demands.

Awaiting your decision before any Phase 1 work.
