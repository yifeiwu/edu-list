# Edu-Domains — Run Summary

_Generated 2026-12-07 03:07 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26973** across **208** countries
- Active: **14456** (54%) · Inaccessible: **12517** (46%)
- Pending queue: **26** unvalidated candidates
- Known registration age: **11825** domains (median 20 yrs)

## Last runs

- Verify (2026-12-07 03:03 UTC): validated 61, +1 Active, re-verified 60, pending left 0
- Curate (2026-12-07 03:07 UTC): 10687 raw candidates, 26 queued, 10615 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4873 | 3660 | 1213 |
| FR | 4125 | 1992 | 2133 |
| CN | 1444 | 161 | 1283 |
| IN | 1017 | 586 | 431 |
| JP | 989 | 290 | 699 |
| ID | 793 | 484 | 309 |
| AU | 777 | 573 | 204 |
| DE | 665 | 377 | 288 |
| RU | 653 | 263 | 390 |
| BR | 644 | 339 | 305 |
| UA | 590 | 257 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 405 | 232 | 173 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14461 |
| `unreachable-dns` | 3633 |
| `fetch-error:ConnectTimeout` | 1689 |
| `low-confidence:http-2xx-html` | 1410 |
| `fetch-error:ConnectionError` | 1389 |
| `fetch-error:SSLError` | 1179 |
| `http-403` | 1140 |
| `empty-body` | 252 |
| `http-500` | 159 |
| `fetch-error:ReadTimeout` | 147 |
| `http-404` | 105 |
| `http-503` | 61 |

## Freshness

- Verified in last 30 days: **4925** (18%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3633**
- Moved pointers (old domain → new): **1117**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 161/1444 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 290/989 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/169 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
