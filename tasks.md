# Tasks: price-watcher

## 1. Prep
- [ ] 1.1 `create_data_table` watchlist + price_history; schemas → `projects/price-watcher/schemas/`
- [ ] 1.2 Build-time decision recorded in README: plain HTTP fetch vs Amazon connection actions per store (test one Amazon URL during prep)

## 2. Build
- [ ] 2.1 `get_workflow_best_practices("monitoring")`; build watcher: cron 2 h → active rows → HTTP fetch (+selector from config) → compare → alert gate (`last_alerted`) → update rows
- [ ] 2.2 Error handling: per-row error output → status update, cron continues across rows
- [ ] 2.3 Validate per node → full workflow → import

## 3. Test
- [ ] 3.1 Seed 3 rows (1 Amazon, 1 simple-store, 1 intentionally broken URL)
- [ ] 3.2 Manual run: success path records history; broken URL marks not_found with a single alert
- [ ] 3.3 Second manual run with unchanged state → no new alert

## 4. Ship
- [ ] 4.1 `publish_workflow`; enable 2 h cadence
- [ ] 4.2 Commit exports + selectors.json + README (`price-watcher: initial build`)
