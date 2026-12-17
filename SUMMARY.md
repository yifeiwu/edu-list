# Edu-Domains — Run Summary

_Generated 2026-12-17 00:47 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27613** across **208** countries
- Active: **14767** (53%) · Inaccessible: **12846** (47%)
- Pending queue: **34** unvalidated candidates
- Known registration age: **12065** domains (median 20 yrs)

## Last runs

- Verify (2026-12-16 22:47 UTC): validated 49, +14 Active, re-verified 15, pending left 0
- Curate (2026-12-17 00:47 UTC): 10700 raw candidates, 34 queued, 10601 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4911 | 3684 | 1227 |
| FR | 4335 | 2099 | 2236 |
| CN | 1460 | 162 | 1298 |
| JP | 1075 | 317 | 758 |
| IN | 1035 | 596 | 439 |
| ID | 825 | 503 | 322 |
| AU | 781 | 577 | 204 |
| DE | 671 | 376 | 295 |
| RU | 662 | 267 | 395 |
| BR | 654 | 343 | 311 |
| UA | 597 | 263 | 334 |
| PL | 500 | 187 | 313 |
| ES | 424 | 272 | 152 |
| GB | 414 | 236 | 178 |
| MX | 379 | 204 | 175 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14772 |
| `unreachable-dns` | 3718 |
| `fetch-error:ConnectTimeout` | 1744 |
| `low-confidence:http-2xx-html` | 1466 |
| `fetch-error:ConnectionError` | 1430 |
| `fetch-error:SSLError` | 1193 |
| `http-403` | 1160 |
| `empty-body` | 258 |
| `http-500` | 166 |
| `fetch-error:ReadTimeout` | 151 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **3668** (13%)
- Older than 90 days: **57** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3718**
- Moved pointers (old domain → new): **1143**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1460 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 317/1075 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/173 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
