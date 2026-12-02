# opencode-db — Windows fork

A Windows-ready fork of [VasilevNStas/opencode-db](https://github.com/VasilevNStas/opencode-db): a CLI that reads OpenCode's local SQLite database so you can list sessions, export conversations, search message history, and audit token costs.

Upstream targets macOS/Linux and the OpenCode **v1** schema. On **Windows with OpenCode 2.x (v2 schema)** it crashes on output and `export` / `digest` / `search` silently return nothing. This fork fixes those, and documents how to actually delete a session on Windows.

![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue) ![License MIT](https://img.shields.io/badge/license-MIT-green)

> [!NOTE]
> **Status:** read-only fork, maintained for Windows. It changes queries and console handling only — it does **not** add database writes. Not published to PyPI; install from this repo.

## Quick start

```powershell
opencode-db list --all --json    # sessions with FULL ids (the table view truncates them)
opencode-db search "keyword"     # full-text across all messages, CJK included
opencode-db export --latest -o D:\out   # archive a session (Markdown; or --format json)
opencode-db stats                # counts, tokens, total cost
```

No `opencode-db` on PATH yet? Use `python -m opencode_db ...` — same commands. See [Install](#install) for the one-time setup.

## Install

```powershell
git clone https://github.com/owofile/opencode-db-windows.git
cd opencode-db-windows
pip install setuptools      # editable builds need it on Python 3.12+
pip install -e .
```

This installs the `opencode-db` command (and `python -m opencode_db`). On Windows the launcher lands in `%APPDATA%\Python\Python3xx\Scripts` — add that to `PATH`, or keep calling `python -m opencode_db`.

**No-build alternative:** drop a one-line file `<python>\site-packages\opencode-db-fork.pth` containing the absolute path to the clone, then `python -m opencode_db` resolves to your checkout and source edits apply live. To force English output every run without flag fatigue, a 3-line `ocdb.cmd` (`python -m opencode_db --lang en %*`) on `PATH` is handy.

## Database location

Windows default: `%USERPROFILE%\.local\share\opencode\opencode.db`. Override with `--db-path` or the `OPENCODE_DB` env var. opencode-db opens it **read-only** and never modifies your database.

## Deleting sessions on Windows

opencode-db cannot delete: `delete` / `prune` / `vacuum` are refused on the v2 schema by upstream until it ships v2 writes. Use OpenCode itself:

```powershell
opencode session delete <full-id>
```

Get the exact ID from `opencode-db list --all --json` (the `.id` field), **not** the table view, which truncates to 24 of the 30-character ID and returns `Session not found`. Deleting a root session cascades to its subagent children, and the delete is irreversible — snapshot first with `opencode-db export --all --format json`.

## Limitations

- **Read-only on v2** — no delete/prune/vacuum through opencode-db (use `opencode session delete`); this fork keeps that upstream guard.
- **`vacuum` is unavailable** on v2 (it would reclaim freed space); `health`/`vacuum` rely on `lsof`/`fuser`, absent on Windows, so `health` reports holders as "unknown" and `vacuum` would need `--skip-lock-check`. `backup` (gzip) works.

## Why this fork exists

Three concrete upstream failures on Windows + OpenCode 2.x, each fixed here:

1. **Console encoding** — the legacy GBK code page (cp936) raised `UnicodeEncodeError` on the `⚠️` migration banner and on CJK session titles. `cli.py` now reconfigures `sys.stdout`/`stderr` to UTF-8 when `sys.platform == "win32"`, so no `PYTHONIOENCODING` is needed.
2. **Empty exports** — v2 moved the message `type` from the JSON `data` blob into its own `session_message.type` column; `_parts_for_message()` read `data.get("type")`, got `None`, and dropped every part, so `export` / `digest` wrote 0 messages. The column value is now threaded through `_parts_for_message(data, msg_type)` and every call site passes `row["type"]`.
3. **Blind search** — `search` only scanned the newest `limit*5` (default 150) rows in Python, so anything older returned "Nothing found". The query is now pushed into SQL (`data LIKE ? ESCAPE '\'`, with `%`/`_` escaped), so it scans the whole database.

Files changed: `opencode_db/store/v2.py` (search + type-column), `opencode_db/cli.py` (UTF-8 stdio), `README.md`.

## Upstream, license, and syncing

Based on [VasilevNStas/opencode-db](https://github.com/VasilevNStas/opencode-db), MIT licensed — see [LICENSE](LICENSE). For the full flag list on every subcommand, run `opencode-db help <command>` or read upstream's README. To pull upstream changes:

```powershell
git remote add upstream https://github.com/VasilevNStas/opencode-db.git
git fetch upstream
git merge upstream/master     # re-resolve the three fixes above if upstream touched them
```
