# NOD.md — Operating the Price Watcher (for Nod)

This document is Nod's entry point to the price-watcher service. If the
workflow, tables, or config do not yet exist, Nod is looking at a change
in progress under `openspec/changes/add-price-watcher/` — do not
invent rows or endpoints; build first, apply later.

## Service Overview

- **Platform:** n8n instance at `https://vmi3328004.contaboserver`
  (hostname as provided to the project; confirm public TLD at build).
- **Workflow:** `Price watcher` — Schedule Trigger every 2 h, single
  runner. It never runs on Simon's machines and is never duplicated.
- **Alert channel:** Telegram (one message per event). The cron is the
  only alert sender. Nod's chat replies are not alerts and must not
  duplicate them.
- **Responsibility split:** the cron checks + alerts; Nod manages rows
  on request and may run on-demand checks.

## Data Tables (n8n data tables)

Schemas are exported to `projects/price-watcher/schemas/`.

**`watchlist`**

| column | notes |
|---|---|
| name | Simon's name for the product |

| column | notes |
|---|---|
| url | product page |
| store | set by Nod from URL domain — never typed by Simon |
| target_price | number, optional for restock-only rows |
| current_price | from the last check; doubles as the previous check's price |
| status | `active` \| `paused` \| `not_found` \| `blocked` \| `parse_error` |
| last_checked | timestamp |
| last_alerted | throttle for reminders/dedup — cron only |
| fail_count | consecutive failed checks; dead-row counter |
| notes | free text |

`price_history`: `watch_id`, `price`, `checked_at` (append-only;
retained even when the row is removed).

## Chat Commands (Simon → Nod)

- `add <url> [target_price]` — infer store from the URL domain; if the
  store has no `selectors.json` entry, stop and tell Simon to add the
  config first. Create the row with status `active`.
- `pause <name>` / `resume <name>` — flips status to `paused` /
  `active`.
- `remove <name>` — deletes the row; keep `price_history`.
- `list` / `status` — dump rows: status, current vs target price, last
  checked.
- `check <name|all>` — on-demand check, contract below.

## On-Demand Check Contract (Nod checks a row immediately)

1. Fetch the page (plain HTTP first; on captcha/403/503 try Nod's own
   browser path; if still blocked, report to Simon and write only
   `status = blocked` + `fail_count` increment — no bogus price).
2. Parse using the store's entry in `selectors.json`, same rules as the
   workflow (two signals: price + availability; never decide state from
   one signal alone).
3. On success write `current_price`, `status`, `last_checked`,
   `fail_count = 0`, and append `price_history`.
4. **Never write `last_alerted`.** Alert transitions remain the cron's
   job so the alert gate stays consistent.
5. Report the result in chat. If the pre-check row state means the row
   "would have alerted" (price crossed target, or restock), say so
   explicitly.

## Parse Config (`selectors.json`)

- Lives at `projects/price-watcher/code/selectors.json`, fetched by the
  workflow from GitHub raw at the start of each run.
- To change or add a store: edit the file in the repo, commit, push.
  Never edit n8n workflow nodes to change selectors.
- Two modes: `json` (endpoint + field paths) and `html` (price CSS
  selector + availability CSS selector). Both signals required.

## Failure Etiquette

- Silence is normal: no state change → no alert.
- Dead row: 18 consecutive failures (~36 h) → one alert, then at most
  one reminder per day.
- `parse_error` means the config is stale (price missing but
  availability marker present) → fix `selectors.json`, not the row.
- Amazon may block plain HTTP: the build-time decision (README, task
  1.2) records whether Amazon rows use connection actions or on-demand
  checks via Nod.
