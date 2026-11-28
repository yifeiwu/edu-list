# Edu-Domains — Run Summary

_Generated 2026-11-28 22:42 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26241** across **207** countries
- Active: **14036** (53%) · Inaccessible: **12205** (47%)
- Pending queue: **45** unvalidated candidates
- Known registration age: **11528** domains (median 20 yrs)

## Last runs

- Verify (2026-11-28 21:01 UTC): validated 69, +29 Active, re-verified 15, pending left 0
- Curate (2026-11-28 22:42 UTC): 10705 raw candidates, 45 queued, 56 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4817 | 3629 | 1188 |
| FR | 3906 | 1878 | 2028 |
| CN | 1419 | 158 | 1261 |
| JP | 985 | 286 | 699 |
| IN | 979 | 558 | 421 |
| ID | 787 | 479 | 308 |
| AU | 765 | 563 | 202 |
| DE | 651 | 369 | 282 |
| RU | 640 | 259 | 381 |
| BR | 633 | 329 | 304 |
| UA | 588 | 255 | 333 |
| PL | 495 | 186 | 309 |
| ES | 422 | 270 | 152 |
| GB | 384 | 217 | 167 |
| KR | 353 | 100 | 253 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14041 |
| `unreachable-dns` | 3571 |
| `fetch-error:ConnectTimeout` | 1637 |
| `low-confidence:http-2xx-html` | 1347 |
| `fetch-error:ConnectionError` | 1343 |
| `fetch-error:SSLError` | 1150 |
| `http-403` | 1130 |
| `empty-body` | 248 |
| `http-500` | 154 |
| `fetch-error:ReadTimeout` | 146 |
| `http-404` | 102 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **5968** (23%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3571**
- Moved pointers (old domain → new): **1082**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 158/1419 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 286/985 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 100/353 (28%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/14 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/5 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/164 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 306 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
