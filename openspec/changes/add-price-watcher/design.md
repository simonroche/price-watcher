# Design — Price Watcher

## Context

The platform is the existing n8n instance at `https://vmi3328004.contaboserver.net`. n8n natively provides the cron scheduler, data tables, HTTP requests, Telegram alerts, and JSON import/export — no new services. Nod is the agent through which Simon manages rows in chat and which can run on-demand checks from either his macOS or Linux machines; the two-signal parse config lives in the repo (`projects/price-watcher/code/selectors.json`) and is fetched at runtime by the workflow from GitHub raw. Motivation: see proposal.md — Why.

## Goals / Non-Goals

**Goals:**
- At most one scheduled watcher: a single n8n cron runner owns all alerting.
- Alert on: target hit, restock (regardless of target price), further price drop ("new low"), and a dead-row reminder — with dedup so silence is the norm.
- Never misinterpret infrastructure problems (config fetch failure, selector rot) as product sell-outs.
- Identical data contract for cron checks and Nod's on-demand checks.

**Non-Goals:**
- Dashboards/charts (history is stored but not visualized); multi-user; auto-discovery (see proposal — Out of Scope).
- Running the scheduler on Simon's machines (macOS/Linux are covered by Nod's on-demand path only).

## Decisions

### D1 — Single runner (`CronOwner`)
The 2 h cron runs only on the contabo n8n instance. Alternative (per-machine cron on macOS + Linux) rejected: two runners race on `last_alerted` and double-alert.

### D2 — Alert state machine via compare-before-write
The workflow reads the row *before* overwriting it, so `row.current_price` is the previous check's price and `row.status` encodes previous availability. No extra state needed.

```
   transition                                alert
   ----------------------------------------------------------
   price known, above target -> <= target     HIT
   price known, <= target -> lower price      NEW LOW (bounded,
                                              cannot spam)
   status not_found/blocked -> price back     RESTOCK (regardless
                                              of target price)
   known -> not_found/blocked                 silent (reminder below)
   unchanged / still above / still gone       silent
```

- `last_alerted` is a throttle only (never the transition source).
- Dead rows: `row.fail_count` increments on every failed check; at 18 consecutive failures (~36 h) one "this watch looks dead" alert fires, then at most one reminder per day via the `last_alerted` gate. `fail_count` resets on any successful check.
- First check ever (empty `current_price`): alert if already ≤ target.

### D3 — Two-signal, two-mode parse config
`selectors.json` keys are store identifiers (inferred from the URL domain at add-time, never typed by hand):

```json
{
  "gstar": {
    "mode": "json",
    "endpoint": "https://www.g-star.com/products/{handle}.js",
    "price": "price",
    "available": "available"
  },
  "amazon": {
    "mode": "html",
    "price": "#corePrice_feature_div .a-offscreen",
    "available": "#availability span"
  }
}
```

- `json` mode (preferred where the store supports it — many are Shopify-family and expose `products/<handle>.js`): stable field paths, no selector rot.
- `html` mode: price CSS selector **and** availability CSS selector. This is what distinguishes sold-out (price gone, availability says unavailable → `not_found`) from selector rot (price gone, availability marker present → `parse_error`) from bot-blocking (HTTP 403/503/captcha → `blocked`).
- Config is fetched from GitHub raw at the start of every run. If the config fetch fails, the run aborts without touching any rows — a config problem must never be read as "product gone".

### D4 — Row statuses
`active | paused | not_found | blocked | parse_error`. Paused rows are filtered out before fetch. `parse_error` requires human (Nod) action on the config; it does not increment toward dead-row alerts differently than other failures.

### D5 — On-demand check contract (Nod)
Nod may check any row immediately (its own HTTP fetch; browser path if blocked):
1. Parse with `selectors.json`, same rules as the workflow.
2. Write `current_price`, `status`, `last_checked`, `fail_count = 0` (on success); append `price_history`.
3. **Never** write `last_alerted` — the cron remains the only alert sender, so the gate stays consistent.
4. Report the result inline in chat; if the row "would have alerted" (hit/restock transition computed from the pre-check row), say so explicitly.
Works identically on macOS and Linux; the VPS cron is unaffected.

### D6 — Telegram message shape
One message per event: watch name, url, observed price (vs target for hits), store, reason (`hit` / `restock` / `new low` / `watch looks dead`). No digests in v1.

### D7 — Amazon fetch mode
Open option set, decided at build (task 1.2) and recorded in README: (a) plain HTTP with realistic headers; (b) Amazon "connection actions" from the n8n workflow; (c) on-demand-only via Nod. On-demand (D5) is always available as the fallback regardless.

### D8 — Nod chat mechanism (n8n AI Agent + Ollama)
Simon chose to **stay on Ollama** (no external LLM API keys). n8n's agent-builder app was rejected: its provider list has no Ollama, and no hosted-LLM credentials exist on the instance. As-built, Nod is a LangChain AI-agent workflow (`workflows/nod.json`, workflow `aDrnFFWDbeKeRhby`): Telegram trigger restricted to Simon's chat → AI Agent (`qwen2.5:7b` via `lmChatOllama`, tool-calling loop verified on-instance) → Telegram reply. Sub-nodes: Postgres chat memory (per chat session, `n8n_chat_histories`); dataTableTools `list_watches` / `add_watch` / `remove_watch` on the `watchlist` table (`add_watch` inserts `status='watch'` only); and a Call-n8n-Workflow-Tool `run_nod_check` → the "Nod check" sub-workflow (`2aAE1Ive6vB277mn`) which implements the D5 contract. The tools Nod exposes can never write `last_alerted`, `fail_count`, `current_price`, `last_checked`, or change `status` after creation — the D2/D5 gate stays with the cron and the check sub-workflow.

## Architecture

C4 Level 1 — System Context:

```mermaid
C4Context
  title System Context - Price Watcher

  Person(simon, "Simon", "Wants target-price and restock alerts")
  Person(nod, "Nod (agent)", "Manages rows via chat, runs on-demand checks on macOS/Linux")
  System(watcher, "Price Watcher", "n8n workflow + data tables watching product pages")

  System_Ext(stores, "Storefronts", "Amazon, G-STAR, drop-style shops")
  System_Ext(github, "GitHub repo", "Hosts selectors.json")
  System_Ext(telegram, "Telegram", "Alert delivery to Simon")

  Rel(simon, nod, "add / pause / remove / check (chat)")
  Rel(nod, watcher, "Reads and writes rows, runs on-demand checks")
  Rel(watcher, stores, "Fetches product pages", "HTTPS")
  Rel(watcher, github, "Fetches parse config", "HTTPS raw")
  Rel(watcher, telegram, "Sends alert messages", "Bot API")
  Rel(telegram, simon, "Delivers alerts")
```

C4 Level 2 — Containers (inside the n8n instance on the VPS):

```mermaid
C4Container
  title Container Diagram - Price Watcher (n8n instance)

  Deployment_Node(vps, "Contabo VPS", "Linux", "vmi3328004 n8n instance") {
    Container(schedule, "Schedule Trigger", "n8n", "Every 2 h, single runner")
    Container(configFetch, "Config Fetch", "n8n HTTP Request", "selectors.json from GitHub raw")
    Container(rows, "Row Query", "n8n Data Table", "Active rows, batch loop")
    Container(fetcher, "Per-row Fetch", "n8n HTTP Request", "Store page, staggered")
    Container(parser, "Parser", "n8n Code + HTML Extract", "json or html mode per store")
    Container(gate, "Compare + Alert Gate", "n8n Code/IF", "Transitions, throttles")
    Container(alerter, "Telegram Sender", "n8n Telegram node", "One message per event")
    ContainerDb(watchlist, "watchlist", "n8n Data Table", "Rows and check state")
    ContainerDb(history, "price_history", "n8n Data Table", "Append-only price log")
  }

  Person(nod, "Nod (agent)", "macOS / Linux")

  Rel(schedule, configFetch, "Triggers run")
  Rel(configFetch, rows, "Config loaded, query rows")
  Rel(rows, fetcher, "Fetch page per row")
  Rel(fetcher, parser, "Extract price + availability")
  Rel(parser, gate, "New price vs row snapshot")
  Rel(gate, watchlist, "Update row state")
  Rel(gate, history, "Append price record")
  Rel(gate, alerter, "On alert transitions")
  Rel(nod, watchlist, "On-demand row updates (same contract)", "chat/API")
```

C4 Level dynamic — a single check runs: query config → rows → for each row: fetch → parse → compare against pre-read row → gate (D2) → update + history (+ message). Per-row error handling (task 2.2) sets the row status and continues; a whole-run failure (config fetch) aborts silently.

## Risks / Trade-offs

- [Selector rot on `html` stores, especially Amazon] → two-signal config surfaces it as `parse_error`, never `not_found`; README runbook: fix config in repo, push, next run picks it up. No node edits.
- [n8n Data Tables maturity] → verify table filters/updates work as expected during task 1.1 before building the workflow.
- [Amazon blocking plain HTTP] → decided at build (task 1.2); on-demand Nod checks are the guaranteed fallback.
- [Run overlap if a run exceeds 2 h] → batch size 1 with small per-row delay; runs of a personal watchlist should finish in minutes; if a run lags, the next instance is harmless because the gate is transition-based.
- [GitHub raw rate / repo moved] → abort run without row writes (config failure is never misread as data).

## Migration Plan

Create tables → seed three test rows (task 3.1) → build workflow node-by-node → validate per node → import → two manual runs (success + dedup check) → publish → enable 2 h cadence → commit exports, selectors.json, README, NOD.md. Rollback: disable the workflow; tables and history are retained.

## Open Questions

- Full public hostname for the n8n instance (`vmi3328004.contaboserver…`) — confirm at build; no design impact.
- Which of G-STAR / drop stores are Shopify-family (json mode candidates) — probe during task 1.2 prep.
