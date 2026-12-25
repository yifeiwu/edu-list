# Edu-Domains — Run Summary

_Generated 2026-12-25 05:43 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28833** across **210** countries
- Active: **15455** (54%) · Inaccessible: **13378** (46%)
- Pending queue: **42** unvalidated candidates
- Known registration age: **12514** domains (median 20 yrs)

## Last runs

- Verify (2026-12-25 01:55 UTC): validated 43, +10 Active, re-verified 15, pending left 0
- Curate (2026-12-25 05:43 UTC): 10708 raw candidates, 42 queued, 10604 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5048 | 3765 | 1283 |
| FR | 4627 | 2242 | 2385 |
| CN | 1493 | 164 | 1329 |
| JP | 1105 | 322 | 783 |
| IN | 1100 | 648 | 452 |
| ID | 852 | 525 | 327 |
| DE | 795 | 457 | 338 |
| AU | 794 | 587 | 207 |
| RU | 677 | 276 | 401 |
| BR | 672 | 356 | 316 |
| UA | 609 | 268 | 341 |
| PL | 505 | 187 | 318 |
| ES | 429 | 276 | 153 |
| GB | 419 | 239 | 180 |
| MX | 413 | 226 | 187 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15460 |
| `unreachable-dns` | 3810 |
| `fetch-error:ConnectTimeout` | 1833 |
| `low-confidence:http-2xx-html` | 1568 |
| `fetch-error:ConnectionError` | 1497 |
| `fetch-error:SSLError` | 1223 |
| `http-403` | 1210 |
| `empty-body` | 270 |
| `http-500` | 174 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 110 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4347** (15%)
- Older than 90 days: **1362** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3810**
- Moved pointers (old domain → new): **1199**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CD`: low Active rate 10/34 (29%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1493 (11%) — check for blocks/stale sources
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
