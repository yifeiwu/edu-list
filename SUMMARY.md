# Edu-Domains — Run Summary

_Generated 2026-12-28 00:44 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29256** across **210** countries
- Active: **15666** (54%) · Inaccessible: **13590** (46%)
- Pending queue: **36** unvalidated candidates
- Known registration age: **12675** domains (median 20 yrs)

## Last runs

- Verify (2026-12-27 21:07 UTC): validated 52, +25 Active, re-verified 15, pending left 0
- Curate (2026-12-28 00:44 UTC): 10700 raw candidates, 36 queued, 10611 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5088 | 3788 | 1300 |
| FR | 4710 | 2278 | 2432 |
| CN | 1506 | 167 | 1339 |
| IN | 1132 | 672 | 460 |
| JP | 1113 | 323 | 790 |
| ID | 861 | 528 | 333 |
| DE | 799 | 461 | 338 |
| AU | 797 | 589 | 208 |
| BR | 679 | 359 | 320 |
| RU | 679 | 278 | 401 |
| UA | 612 | 271 | 341 |
| PL | 506 | 188 | 318 |
| GB | 433 | 249 | 184 |
| ES | 431 | 277 | 154 |
| MX | 420 | 229 | 191 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15671 |
| `unreachable-dns` | 3842 |
| `fetch-error:ConnectTimeout` | 1869 |
| `low-confidence:http-2xx-html` | 1620 |
| `fetch-error:ConnectionError` | 1518 |
| `fetch-error:SSLError` | 1237 |
| `http-403` | 1231 |
| `empty-body` | 277 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 156 |
| `http-404` | 114 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4545** (16%)
- Older than 90 days: **3060** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3842**
- Moved pointers (old domain → new): **1219**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1506 (11%) — check for blocks/stale sources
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
