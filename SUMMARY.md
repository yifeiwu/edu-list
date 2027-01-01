# Edu-Domains — Run Summary

_Generated 2027-01-01 22:36 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29774** across **210** countries
- Active: **15936** (54%) · Inaccessible: **13838** (46%)
- Pending queue: **29** unvalidated candidates
- Known registration age: **12880** domains (median 20 yrs)

## Last runs

- Verify (2027-01-01 17:53 UTC): validated 39, +7 Active, re-verified 15, pending left 0
- Curate (2027-01-01 22:36 UTC): 10698 raw candidates, 29 queued, 53 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5116 | 3806 | 1310 |
| FR | 4803 | 2322 | 2481 |
| CN | 1534 | 168 | 1366 |
| IN | 1175 | 701 | 474 |
| JP | 1118 | 325 | 793 |
| ID | 876 | 537 | 339 |
| AU | 807 | 594 | 213 |
| DE | 802 | 464 | 338 |
| RU | 689 | 283 | 406 |
| BR | 686 | 363 | 323 |
| UA | 615 | 272 | 343 |
| PL | 507 | 188 | 319 |
| GB | 453 | 261 | 192 |
| ES | 434 | 277 | 157 |
| MX | 427 | 233 | 194 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15941 |
| `unreachable-dns` | 3889 |
| `fetch-error:ConnectTimeout` | 1900 |
| `low-confidence:http-2xx-html` | 1684 |
| `fetch-error:ConnectionError` | 1543 |
| `http-403` | 1253 |
| `fetch-error:SSLError` | 1252 |
| `empty-body` | 280 |
| `http-500` | 176 |
| `fetch-error:ReadTimeout` | 160 |
| `http-404` | 117 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4783** (16%)
- Older than 90 days: **4909** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3889**
- Moved pointers (old domain → new): **1243**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 168/1534 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 325/1118 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/379 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/180 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 302 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
