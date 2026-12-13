# AGENTS.md

Small single-file Python CLI that polls URLs and files on a schedule and alerts to
Slack, optionally adding a Claude-generated explanation of why the change matters.

## Layout

- `monitor.py` — all logic: URL/file checks, hashing, AI context, Slack dispatch, main loop.
- `monitors.yaml` — default config (loaded when `--config` is omitted).
- `requirements.txt` — `anthropic`, `requests`, `pyyaml`.
- `.env.example` — names of the expected environment variables (no values).
- No package, no `src/`, no test suite, no CI, no lint/format config.

## Setup and run

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
export ANTHROPIC_API_KEY=...     # optional; see fallbacks below
export SLACK_WEBHOOK_URL=...     # optional
python monitor.py --config monitors.yaml
```

Requires Python 3.10+ (`str | None` annotations are evaluated at import time).

There is nothing else to run: no tests, linter, formatter, build, or packaging step
is defined, so do not go looking for `pytest`/`ruff`/`make` targets.

## Monitor config

`monitors.yaml` holds a `monitors:` list. Each entry uses `name`, `type` (`url` or
`file`), `target`, `interval_seconds`, and for files an optional `pattern`.

The loop wakes every 5 seconds and re-checks each monitor once its
`interval_seconds` has elapsed, so the effective granularity is 5 seconds.

## Gotchas (verified against the code, not the README)

- The README is out of date. The documented one-off mode
  `python monitor.py --url ... --interval ...` does **not** exist; the only flag is
  `--config` (default `monitors.yaml`). `--url`/`--interval` raise
  "unrecognized arguments".
- Email alerting is not implemented. `SMTP_USER`/`SMTP_PASS` in `.env.example` are
  unused; Slack is the only outbound channel.
- `alert_on` in a monitor entry is ignored. Alerting is fixed: a `url` monitor alerts
  on content-hash change or HTTP status >= 400; a `file` monitor alerts when `pattern`
  is present or the file's hash changes.
- An unknown `type` is skipped silently — only `url` and `file` are handled.
- State (last hash and timestamp per monitor) lives in memory only. Restarting
  resets it, so the first check after a restart never reports a content change.
- Without `ANTHROPIC_API_KEY`, `ai_context()` returns the raw change description
  instead of calling Claude. Without `SLACK_WEBHOOK_URL`, alerts print to stdout as
  `[ALERT] <name>: <message>` rather than being sent.

## Style

Keep the existing shape: module-level `client` and `SLACK_WEBHOOK`, small plain
functions with type hints, and no framework. Add new monitor types as another branch
in the `type` dispatch inside `run_monitors()`.
