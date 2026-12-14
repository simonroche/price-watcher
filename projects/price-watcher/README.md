# Price Watcher — Store Fetch Decisions

Records the per-store fetch decisions required by OpenSpec `add-price-watcher` task 1.2.
Probed 2026-12-14 from a clean plain-HTTP client (curl, desktop Chrome UA + `Accept-Language: en-US`).

## Amazon — plain HTTP: BLOCKED

Probes (all identical responses):

- `https://www.amazon.com/dp/B08N5WRWNW` → **404**, 1147 bytes, title `Page Not Found`, body contains `api-services-support@amazon.com`
- `https://www.amazon.com/Echo-Dot-4th-Gen-Smart-speaker-Charcoal/dp/B08N5WRWNW` (slug URL) → same 404 / 1147 bytes
- `https://www.amazon.com/dp/B01KBGO5HI` → same 404 / 1147 bytes
- `https://www.amazon.com/gp/product/B08N5WRWNW` → same 404 / 1147 bytes
- `https://smile.amazon.com/dp/B08N5WRWNW` → **301** (redirect)

Conclusion: blanket anti-bot soft-block (fake 404, no captcha or 403/503 served to plain HTTP). **Decision: plain-HTML fetching is not viable for the cron.**

Fetch mode for Amazon rows:

1. **Keepa API fallback (planned)** — sanctioned alternative; needs a Keepa API key supplied by Simon via Nod. Once available, add a `keepa` json-mode entry to `selectors.json` (Keepa `/product` endpoint exposes `stats.current[]` price history and live availability).
2. Until then: cron fetches of `amazon` rows must result in `status = blocked` + `fail_count` increment (dead-row etiquette), never a bogus price.
3. The `html` selectors kept in `selectors.json` serve Nod's browser-path fallback (NOD.md on-demand check step 1) for on-demand checks only.

## G-STAR — plain HTTP: WORKS via GraphQL (not Shopify-family)

G-STAR (`www.g-star.com`, `g-star.com` URLs) is a client-rendered Next.js site, **not** Shopify-family — there is no `products/<handle>.js` endpoint (`/en_us/products.json` → 302). Algolia search key is not exposed client-side (only an insights key that cannot search), so HTML/Algolia paths were abandoned.

**Decision: json mode via G-STAR's own GraphQL API over plain HTTP, no authentication.**

- Endpoint: `POST https://www.g-star.com/hub`
- Headers: `Content-Type: application/json`, `Origin: https://www.g-star.com`
- Body (product code from the last URL path segment, uppercased):

```json
{"query":"{ product(siteType: gstar, code: \"D22889-D788-H089\", locale: \"en_us\") { code name url price { value currencyIso } fromPrice { value currencyIso } stockInformation { stockLevel } sizeInformation { sizes { value purchasable notPurchasableDueToStock } } } }"}
```

Verified live against `/en_us/shop/women/jeans/d22889-d788-h089` — returns:

- `price.value / currencyIso` — current price (119 USD; `fromPrice` 170 = was-price)
- `stockInformation.stockLevel` — e.g. `PLENTY`
- `sizeInformation.sizes[]` — per-size `purchasable` / `notPurchasableDueToStock` (the availability signal)

Gotchas baked into `selectors.json`:

- `locale` must be the **quoted string** `"en_us"` — bare GraphQL enum literal forms (`en_US`, `EN_US`, …) all fail Apollo validation.
- `siteType` is the enum `gstar` (found in `__NEXT_DATA__`, not guessable from code).
- Introspection is disabled; query/fragment shapes were mined from the site's JS chunks (`SizeFields`, `StyleVariantFields`, `PriceFields`).
- Stock level values other than `PLENTY` were not enumerated; the two-signal rule (sizes `purchasable` any-true + stockLevel) protects against mislabeling.

## Summary table

| store | cron fetch mode | on-demand fallback | open item |
|---|---|---|---|
| amazon | Keepa API (pending key) | Nod browser path + `html` selectors | Keepa API key from Simon/Nod |
| gstar | json — `POST /hub` GraphQL | same as cron (plain HTTP works) | none |

Task 1.1 table creation and task 2.x workflow build happen on the n8n instance; see `openspec/changes/add-price-watcher/tasks.md`.
