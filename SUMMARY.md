# Edu-Domains — Run Summary

_Generated 2026-12-25 09:04 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28877** across **210** countries
- Active: **15485** (54%) · Inaccessible: **13392** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12532** domains (median 20 yrs)

## Last runs

- Verify (2026-12-25 09:04 UTC): validated 59, +29 Active, re-verified 15, pending left 0
- Curate (2026-12-25 05:43 UTC): 10708 raw candidates, 42 queued, 10604 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5055 | 3770 | 1285 |
| FR | 4636 | 2246 | 2390 |
| CN | 1497 | 166 | 1331 |
| JP | 1105 | 322 | 783 |
| IN | 1101 | 649 | 452 |
| ID | 852 | 526 | 326 |
| DE | 796 | 458 | 338 |
| AU | 794 | 587 | 207 |
| RU | 677 | 276 | 401 |
| BR | 673 | 356 | 317 |
| UA | 609 | 268 | 341 |
| PL | 505 | 187 | 318 |
| ES | 429 | 276 | 153 |
| GB | 421 | 241 | 180 |
| MX | 413 | 226 | 187 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15490 |
| `unreachable-dns` | 3811 |
| `fetch-error:ConnectTimeout` | 1836 |
| `low-confidence:http-2xx-html` | 1572 |
| `fetch-error:ConnectionError` | 1499 |
| `fetch-error:SSLError` | 1224 |
| `http-403` | 1211 |
| `empty-body` | 270 |
| `http-500` | 174 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 110 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4406** (15%)
- Older than 90 days: **1347** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3811**
- Moved pointers (old domain → new): **1201**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CD`: low Active rate 10/34 (29%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 166/1497 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/19 (26%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 322/1105 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 28/176 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 299 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
