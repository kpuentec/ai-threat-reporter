# AI Threat Reporter (archived)

This project is closed. The repository is kept so that what it was, and
what changed, can be checked.

## What it was

A web app that sent a pasted log snippet or URL to a single Google Gemini
API call and displayed the reply as a threat report, with severity, impact
and remediation. Supabase auth, per-user history, a stats page and daily
usage limits were built around that call.

## The assessment

In December 2026, before any new work, every tracked file was assessed.
The assessment is [FINDINGS.md](FINDINGS.md), published as written. Its
central finding is that the tool's output could not be measured right or
wrong. There were no tests, no ground truth, and no false-positive rate,
and the code was almost entirely glue around the one model call. It also
lists security problems in a security tool:
- pasted logs were sent to the model provider and stored in cleartext;
- the backend's database role bypassed row-level security;
- a keyword fallback returned guesses in the same shape as model verdicts.

## What replaced it

The assessment recommended rebuilding rather than extending, and nothing
was ported. The rebuild is **[overgrant](https://github.com/kpuentec/overgrant)**.
It is a TypeScript CLI that records an AI agent's MCP tool calls, reports
the tools it was granted and never used, and derives a narrower policy. It
also publishes, on a scored corpus, how often its own policies are wrong.

## State of this repository

The code is as it was when assessed. Since then, only this README,
FINDINGS.md and the schema migration FINDINGS.md cites
(`migrations/initial_schema.sql`) have been added. The original README is
in the git history. As of 2026-12-23 the deployment at
ai-threat-reporter.vercel.app still serves the app, and it is not
maintained.
