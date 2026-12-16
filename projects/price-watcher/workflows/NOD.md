# NOD.md — Using Nod (price-watcher chat agent)

Nod is the conversational front end to the price watcher on the Contabo n8n
instance. Exported workflow: `workflows/nod.json` (id `aDrnFFWDbeKeRhby`,
published).

## Setup

- Telegram bot **@omen1902_bot** (credential `omen1902_bot`), private DM with
  Simon only — the trigger is filtered to chat id `8271554807`; other chats
  are ignored.
- Brain: Ollama `qwen2.5:7b` (temperature 0.2) running on the same n8n host.
- Memory: Postgres Chat Memory persists the conversation per chat in
  `n8n_chat_histories`, so context survives n8n restarts.

## What you can say

Anything natural language works; the common phrasings:

| Say | What happens |
|---|---|
| `list watches` | Pulls every row from the watchlist data table and formats name, URL, store, target vs current price, status, last checked / alerted, fail count, notes. |
| paste a product URL | Nod inserts a watch row (`add_watch`). It asks for a target price only if you did not give one; the store label is guessed from the domain (e.g. `gstar`). |
| `check <name>` | Runs the **Nod check** sub-workflow for that row and reports what the cron *would* do next (see below). |
| `remove <name>` | Deletes that row (`remove_watch`). |

The agent system prompt forbids it from touching the cron-owned fields
(`current_price`, `status`, `last_checked`, `last_alerted`, `fail_count`) —
its tools can only insert/remove watch rows and run the check (design D8).

## `check <name>` — the safe dry-run

Nod check (workflows/nod-check.json, invoked only via `run_nod_check`) is a
read-mostly contract against one row:

- fetches the live page with the store's fetch mode (see README.md),
- updates **only** `last_checked` (and appends a `price_history` row),
- reports `price x / target y / in stock: yes` + `row status: active -> active`
  + `would-have-alerted: no`,
- never alerts: `last_alerted` is deliberately untouched — alerting happens
  exclusively in the 2-hour cron (`price-watcher-2h`).

Row contract was verified by direct sub-workflow execution (2026-12-16):
only `last_checked` moved, exactly one history row appended, sibling rows
untouched. The in-chat `check <name>` path is exercised by sending
`check TEST A hit` to the bot.

## UI behaviour

- **Typing indicator**: a parallel loop (`Nigel is typing` → `Wait 4s` →
  `Still typing?`) re-sends the Telegram `typing` chat action every 4s while
  the model works; it stops when the reply lands or after ~13 loops (~53s).
- **Replies are Telegram HTML**, sanitized by the `To Plain` code node: the
  agent's markdown is converted (`**bold**` → `<b>…</b>`, backticks →
  `<code>…</code>`) and `<`, `>`, `&` are HTML-escaped, then `Send Reply`
  sets `parse_mode: HTML`. (Unset parse_mode in telegram v1.2 falls back to
  legacy Markdown, which mis-parsed underscores as italics — do not remove
  the explicit mode.)

## Reliability notes

- Ollama occasionally OOM-crashes mid-run ("Workflow did not finish,
  possible out-of-memory issue", e.g. exec 310058) — sending the same message
  again works.
- A failed/failed-parse send never partial-sends: worst case you see no reply;
  check recent executions of `Nod` on the n8n UI before debugging.

## Data locations

- Data tables: `watchlist` (`1Uu3QYWJxXu0Omfd`), `price_history`
  (`Mfy4PnScAJ4yarPs`); schemas in `../schemas/`.
- Fetch decisions per store (incl. the Nod browser fallback for Amazon):
  see `../README.md`.
