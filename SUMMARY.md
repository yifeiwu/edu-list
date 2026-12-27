# Edu-Domains — Run Summary

_Generated 2026-12-27 02:42 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29147** across **210** countries
- Active: **15596** (54%) · Inaccessible: **13551** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12632** domains (median 20 yrs)

## Last runs

- Verify (2026-12-27 02:42 UTC): validated 47, +13 Active, re-verified 15, pending left 0
- Curate (2026-12-27 01:17 UTC): 10695 raw candidates, 31 queued, 10609 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5079 | 3780 | 1299 |
| FR | 4690 | 2267 | 2423 |
| CN | 1506 | 167 | 1339 |
| IN | 1122 | 663 | 459 |
| JP | 1112 | 322 | 790 |
| ID | 858 | 527 | 331 |
| DE | 798 | 460 | 338 |
| AU | 795 | 587 | 208 |
| RU | 679 | 278 | 401 |
| BR | 677 | 358 | 319 |
| UA | 610 | 269 | 341 |
| PL | 506 | 188 | 318 |
| GB | 432 | 248 | 184 |
| ES | 430 | 276 | 154 |
| MX | 419 | 228 | 191 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15601 |
| `unreachable-dns` | 3839 |
| `fetch-error:ConnectTimeout` | 1862 |
| `low-confidence:http-2xx-html` | 1613 |
| `fetch-error:ConnectionError` | 1516 |
| `fetch-error:SSLError` | 1235 |
| `http-403` | 1227 |
| `empty-body` | 274 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 113 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4535** (16%)
- Older than 90 days: **2624** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3839**
- Moved pointers (old domain → new): **1211**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1506 (11%) — check for blocks/stale sources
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
