# Edu-Domains — Run Summary

_Generated 2026-12-26 08:44 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29013** across **210** countries
- Active: **15542** (54%) · Inaccessible: **13471** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12583** domains (median 20 yrs)

## Last runs

- Verify (2026-12-26 08:44 UTC): validated 48, +14 Active, re-verified 15, pending left 0
- Curate (2026-12-26 05:05 UTC): 10697 raw candidates, 31 queued, 10614 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5070 | 3777 | 1293 |
| FR | 4659 | 2252 | 2407 |
| CN | 1499 | 167 | 1332 |
| IN | 1114 | 658 | 456 |
| JP | 1107 | 322 | 785 |
| ID | 855 | 525 | 330 |
| DE | 796 | 458 | 338 |
| AU | 795 | 587 | 208 |
| RU | 678 | 277 | 401 |
| BR | 676 | 358 | 318 |
| UA | 610 | 269 | 341 |
| PL | 505 | 187 | 318 |
| ES | 430 | 276 | 154 |
| GB | 427 | 244 | 183 |
| MX | 416 | 227 | 189 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15547 |
| `unreachable-dns` | 3822 |
| `fetch-error:ConnectTimeout` | 1847 |
| `low-confidence:http-2xx-html` | 1592 |
| `fetch-error:ConnectionError` | 1511 |
| `fetch-error:SSLError` | 1230 |
| `http-403` | 1220 |
| `empty-body` | 270 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 112 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4462** (15%)
- Older than 90 days: **1980** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3822**
- Moved pointers (old domain → new): **1207**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CD`: low Active rate 10/34 (29%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1499 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/19 (26%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 322/1107 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/378 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/177 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 300 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
