# Edu-Domains — Run Summary

_Generated 2026-12-27 01:17 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29115** across **210** countries
- Active: **15585** (54%) · Inaccessible: **13530** (46%)
- Pending queue: **31** unvalidated candidates
- Known registration age: **12621** domains (median 20 yrs)

## Last runs

- Verify (2026-12-26 23:11 UTC): validated 53, +13 Active, re-verified 15, pending left 0
- Curate (2026-12-27 01:17 UTC): 10695 raw candidates, 31 queued, 10609 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5076 | 3777 | 1299 |
| FR | 4681 | 2265 | 2416 |
| CN | 1503 | 167 | 1336 |
| IN | 1122 | 663 | 459 |
| JP | 1112 | 322 | 790 |
| ID | 856 | 525 | 331 |
| DE | 797 | 459 | 338 |
| AU | 795 | 587 | 208 |
| RU | 679 | 278 | 401 |
| BR | 676 | 358 | 318 |
| UA | 610 | 269 | 341 |
| PL | 506 | 188 | 318 |
| ES | 430 | 276 | 154 |
| GB | 430 | 247 | 183 |
| MX | 418 | 228 | 190 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15590 |
| `unreachable-dns` | 3835 |
| `fetch-error:ConnectTimeout` | 1854 |
| `low-confidence:http-2xx-html` | 1611 |
| `fetch-error:ConnectionError` | 1514 |
| `fetch-error:SSLError` | 1232 |
| `http-403` | 1226 |
| `empty-body` | 274 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 113 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4488** (15%)
- Older than 90 days: **2639** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3835**
- Moved pointers (old domain → new): **1210**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1503 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 322/1112 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/378 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/177 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
