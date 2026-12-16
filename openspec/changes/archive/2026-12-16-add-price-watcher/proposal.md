# Proposal

## Why
Shopping requires tab-refreshing. Simon wants target-price and restock alerts on named product pages (Amazon orders, G-STAR, Kickstarter-style drops) with no spam.

## What Changes
- New data tables **`watchlist`** (name, url, store, target_price, current_price, status, last_checked, last_alerted, fail_count, notes) and **`price_history`** (watch_id, price, checked_at)
- New **n8n workflow "Price watcher"** on the contabo n8n instance (single runner, cron every 2 h): fetch selectors.json from GitHub raw → per-store fetch → parse → compare → alert gate → single Telegram alert on hit, restock (regardless of target price), new-low, or dead-row reminder
- Store selector config committed as `projects/price-watcher/code/selectors.json` (config-in-repo, not per-node edits), supporting both `json` and `html` modes per store, each with a price signal and an availability signal
- Nod manages rows from chat (add/pause/resume/remove/list/check) and performs on-demand checks against a defined row contract
- GitHub artifacts: `projects/price-watcher/`

## Capabilities

### New Capabilities
- `price-watcher`: Scheduled product-price and availability watching with dedup-limited alerting, per-store parse configuration, and a chat-managed watchlist.

### Modified Capabilities
<!-- none - this is the founding change; no existing specs -->

## Out of Scope
- Web dashboard, price charts, or history visualization
- Auto-discovery of products Simon has not added
- Multi-user support
- Price prediction or deal ranking

## Impact
- Adds capability `specs/price-watcher/spec.md` on archive
- Affected: two n8n data tables, one n8n workflow, Telegram alerts, Nod chat commands
- Known risk handled in design: bot-hostile stores — fallback to Amazon connection actions or on-demand Nod check; decided at build, recorded in README
- macOS and Linux: covered by Nod's on-demand check path (works identically on both); the cron itself runs only on the Linux n8n instance
- Owners: Nod (build)
