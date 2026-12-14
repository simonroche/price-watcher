## Why
Shopping requires tab-refreshing. Simon wants target-price and restock alerts on named product pages (Amazon orders, G-STAR, Kickstarter-style drops) with no spam.

## What Changes
- New data tables **`watchlist`** (name, url, store, target_price, current_price, status, last_checked, last_alerted, notes) and **`price_history`** (watch_id, price, checked_at)
- New workflow **Price watcher** (cron every 2 h): HTTP fetch → per-store HTML selector from a repo config → compare → single Telegram alert on hit or restock
- Store selector config committed as `projects/price-watcher/code/selectors.json` (config-in-repo, not per-node edits)
- Nod manages rows from chat (add/pause/remove)
- GitHub artifacts: `projects/price-watcher/`

## Impact
- Adds capability `specs/price-watcher/spec.md` on archive
- Affected: two new tables, one new workflow, Telegram alerts
- Known risk handled in design: bot-hostile stores — fallback to Amazon connection actions or on-demand Nod check; decided at build, recorded in README
- Owners: Nod (build)
