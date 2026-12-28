# Edu-Domains — Run Summary

_Generated 2026-12-28 01:10 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29295** across **210** countries
- Active: **15693** (54%) · Inaccessible: **13602** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12693** domains (median 20 yrs)

## Last runs

- Verify (2026-12-28 01:10 UTC): validated 54, +26 Active, re-verified 15, pending left 0
- Curate (2026-12-28 00:44 UTC): 10700 raw candidates, 36 queued, 10611 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5090 | 3790 | 1300 |
| FR | 4719 | 2285 | 2434 |
| CN | 1507 | 167 | 1340 |
| IN | 1139 | 677 | 462 |
| JP | 1113 | 323 | 790 |
| ID | 861 | 528 | 333 |
| DE | 799 | 461 | 338 |
| AU | 797 | 589 | 208 |
| RU | 680 | 278 | 402 |
| BR | 679 | 359 | 320 |
| UA | 612 | 271 | 341 |
| PL | 506 | 188 | 318 |
| GB | 433 | 249 | 184 |
| ES | 431 | 277 | 154 |
| MX | 422 | 229 | 193 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15698 |
| `unreachable-dns` | 3848 |
| `fetch-error:ConnectTimeout` | 1869 |
| `low-confidence:http-2xx-html` | 1621 |
| `fetch-error:ConnectionError` | 1520 |
| `fetch-error:SSLError` | 1236 |
| `http-403` | 1233 |
| `empty-body` | 276 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 156 |
| `http-404` | 114 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4599** (16%)
- Older than 90 days: **3045** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3848**
- Moved pointers (old domain → new): **1222**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1507 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 323/1113 (29%) — check for blocks/stale sources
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
