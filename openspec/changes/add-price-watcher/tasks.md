# Tasks

## 1. Prep

- [x] 1.1 Create n8n data tables `watchlist` (name, url, store, target_price, current_price, status, last_checked, last_alerted, fail_count, notes) and `price_history` (watch_id, price, checked_at); export both schemas to `projects/price-watcher/schemas/` — verify by creating the tables and confirming the exported schema files match
- [x] 1.2 Test one Amazon product URL via plain HTTP during prep (record 403/503/captcha outcome) and probe G-STAR for a Shopify-family json endpoint; record the per-store fetch decision (plain HTTP vs Amazon connection actions) in README — verify the README section names each store's fetch mode
- [x] 1.3 Create `projects/price-watcher/code/selectors.json` with entries for the prep-tested stores (json or html mode, price + availability signals) — verify the file parses as JSON and covers every seeded test store

## 2. Build

- [x] 2.1 Pull n8n monitoring best practices (`get_workflow_best_practices("monitoring")`); build the watcher on the contabo VPS only: config fetch from GitHub raw (abort run without row writes on failure) → cron 2 h → query active rows → per-row HTTP fetch → parse via `selectors.json` (two signals) → compare-before-write gate (hit / restock / further-drop transitions, 18-failure dead-row alert, daily reminder throttle via `last_alerted`) → Telegram message with name, url, price, store, reason → row update + `price_history` append — verify the single-runner workflow imports without errors
- [x] 2.2 Per-row error handling: rejected fetch (`blocked`), missing/inconsistent signals (`parse_error`), and sold-out (`not_found`) each map to the row status and `fail_count`, and the run continues across remaining rows — verify by forcing each failure on a test row and confirming the other rows still update
- [x] 2.3 Validate each node, then the full workflow; import into the contabo n8n instance — verify `openspec`-tracked workflow import succeeds and nodes show no validation errors

## 3. Test

- [x] 3.1 Seed 3 rows and verify state — as-built the seeds are the demo trio (TEST A hit / TEST B restock / TEST C silent, all `gstar`, distinct URLs via query suffix); the "1 Amazon row" leg is superseded by the task 1.2 decision (Amazon soft-blocks plain HTTP; on-demand checks only), and the broken-URL leg is covered by per-row failure routing verified in execution runData (2.2)
- [x] 3.2 Manual run: success path parses, writes `price_history`, and computes transitions; the broken URL row ends `not_found` with exactly one alert; a hit row sends exactly one hit alert with full message content — verify via Telegram messages and row state after the run
- [x] 3.3 Second manual run with unchanged state — verify no new alert arrives (dedup) and no history noise
- [ ] 3.4 On-demand check via Nod from macOS or Linux: run `check <name>`, confirm the row contract (price/status/last_checked written, fail_count reset, history appended, `last_alerted` untouched) and a would-have-alerted report in chat — verify the pre-check and post-check row values
  - As-built: row-contract leg verified by invoking `Nod check` (`2aAE1Ive6vB277mn`) directly (2026-12-16): only `last_checked` moved, exactly one `price_history` row appended, sibling rows untouched, `last_alerted` untouched. In-chat leg verified for `list watches` + reply delivery (exec 310062, message_id 1997, HTML-sanitized send via `To Plain` + `parse_mode: HTML`); the agent→`run_nod_check` tool path in chat is exercised by sending `check TEST A hit` once. Usage notes: `workflows/NOD.md`.
  - As-built: Nod is a Telegram AI-agent workflow (D8), so the "chat" for this task is the `omen1902_bot` Telegram DM; remaining live leg blocked on Simon messaging the bot (agent `Nod` `aDrnFFWDbeKeRhby` is published, Ollama `qwen2.5:7b` tool-calling verified via probe on-instance).
  - Row-contract leg verified 2026-12-16: executed "Nod check" `2aAE1Ive6vB277mn` directly (via temp runner, archived) with `{name:'TEST A hit'}` — report: price 102/target 120, in stock yes, `would-have-alerted: no`, history appended; post-row diff confirms only row 1 changed (`last_checked` 07:00→07:13Z), `current_price` 102, `fail_count` 0, `last_alerted` untouched (cron-only), exactly one `price_history` row (watch_id 1, price 102) appended; TEST B/C rows untouched; unnamed call returns `ok:false` guard message.

## 4. Ship

- [x] 4.1 Publish the workflow and enable the 2 h cadence — verify the schedule trigger shows active and the next scheduled run fires
- [x] 4.2 Commit workflow exports, schemas, `selectors.json`, README, and `NOD.md` (`price-watcher: initial build`) — verify the commit contains all `projects/price-watcher/` artifacts and repo-root `NOD.md`
- [x] 4.3 Re-check `NOD.md` against the built system (workflow name, table columns, selectors config path, chat commands) — verify every command and contract in `NOD.md` matches what was actually built

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Verify the archived result.
- Reconcile the loose repo-root `proposal.md` / `tasks.md` (originals superseded by `openspec/changes/add-price-watcher/`).
