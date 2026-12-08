# Catalog stock sync

**Problem.** A storefront exposed no documented API, and stock had to be read on a schedule. Scraping the rendered category pages broke on markup changes and missed data behind the page.

**Constraints.** About 10k SKUs; every pass had to survive interruptions; the output needed to be queryable offline; the storefront was the only source.

**What I built.**

- Pulled the SKU list from the sitemap.
- Captured the storefront session and found the internal product JSON the page used.
- Read it directly with `curl_multi` (six concurrent requests) instead of parsing HTML.
- Stored SKU, name, variant, quantity, status and price in SQLite.
- Added a resume mode: completed SKUs are skipped, incomplete ones are retried, and a dropped pass continues from the checkpoint.

```mermaid
flowchart LR
  S[sitemap] --> Q[SKU list]
  Q --> F[product JSON]
  F --> D[(SQLite)]
  D --> R[resume checkpoint]
  D --> C[change log]
```

**Result.** The last full pass covered 9,621 of 9,845 SKUs and 1,597,494 units: 8,358 in stock, 1,256 notify-me, 224 unavailable. The pass resumed after a network drop instead of starting over.

**Stack.** PHP, curl_multi, SQLite, XAMPP.

**Withheld.** Target, endpoint, product data and customer list.
