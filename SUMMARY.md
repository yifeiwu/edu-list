# Edu-Domains — Run Summary

_Generated 2026-12-31 06:21 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29637** across **210** countries
- Active: **15874** (54%) · Inaccessible: **13763** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12817** domains (median 20 yrs)

## Last runs

- Verify (2026-12-31 06:21 UTC): validated 49, +21 Active, re-verified 15, pending left 0
- Curate (2026-12-31 02:17 UTC): 10700 raw candidates, 34 queued, 10611 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5111 | 3803 | 1308 |
| FR | 4785 | 2313 | 2472 |
| CN | 1518 | 168 | 1350 |
| IN | 1167 | 696 | 471 |
| JP | 1117 | 326 | 791 |
| ID | 871 | 532 | 339 |
| AU | 802 | 591 | 211 |
| DE | 801 | 463 | 338 |
| RU | 688 | 283 | 405 |
| BR | 686 | 363 | 323 |
| UA | 614 | 272 | 342 |
| PL | 507 | 188 | 319 |
| GB | 449 | 259 | 190 |
| ES | 434 | 277 | 157 |
| MX | 426 | 232 | 194 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15879 |
| `unreachable-dns` | 3870 |
| `fetch-error:ConnectTimeout` | 1891 |
| `low-confidence:http-2xx-html` | 1665 |
| `fetch-error:ConnectionError` | 1540 |
| `http-403` | 1245 |
| `fetch-error:SSLError` | 1245 |
| `empty-body` | 280 |
| `http-500` | 176 |
| `fetch-error:ReadTimeout` | 158 |
| `http-404` | 117 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4625** (16%)
- Older than 90 days: **4388** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3870**
- Moved pointers (old domain → new): **1237**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 168/1518 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 326/1117 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/379 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/180 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 299 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
