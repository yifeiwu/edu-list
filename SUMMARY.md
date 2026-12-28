# Edu-Domains — Run Summary

_Generated 2026-12-28 18:44 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29345** across **210** countries
- Active: **15718** (54%) · Inaccessible: **13627** (46%)
- Pending queue: **33** unvalidated candidates
- Known registration age: **12705** domains (median 20 yrs)

## Last runs

- Verify (2026-12-28 08:13 UTC): validated 65, +25 Active, re-verified 15, pending left 0
- Curate (2026-12-28 18:44 UTC): 10700 raw candidates, 33 queued, 53 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5094 | 3791 | 1303 |
| FR | 4730 | 2289 | 2441 |
| CN | 1508 | 167 | 1341 |
| IN | 1142 | 679 | 463 |
| JP | 1114 | 324 | 790 |
| ID | 862 | 528 | 334 |
| DE | 800 | 462 | 338 |
| AU | 798 | 589 | 209 |
| RU | 680 | 278 | 402 |
| BR | 679 | 359 | 320 |
| UA | 612 | 271 | 341 |
| PL | 506 | 188 | 318 |
| GB | 434 | 250 | 184 |
| ES | 432 | 277 | 155 |
| MX | 423 | 230 | 193 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15723 |
| `unreachable-dns` | 3850 |
| `fetch-error:ConnectTimeout` | 1874 |
| `low-confidence:http-2xx-html` | 1627 |
| `fetch-error:ConnectionError` | 1521 |
| `fetch-error:SSLError` | 1239 |
| `http-403` | 1234 |
| `empty-body` | 277 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 157 |
| `http-404` | 116 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4664** (16%)
- Older than 90 days: **3030** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3850**
- Moved pointers (old domain → new): **1224**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1508 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 324/1114 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/378 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/177 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
