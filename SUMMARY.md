# Edu-Domains — Run Summary

_Generated 2026-12-14 04:14 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27429** across **208** countries
- Active: **14674** (53%) · Inaccessible: **12755** (47%)
- Pending queue: **35** unvalidated candidates
- Known registration age: **12010** domains (median 20 yrs)

## Last runs

- Verify (2026-12-13 23:16 UTC): validated 56, +26 Active, re-verified 15, pending left 0
- Curate (2026-12-14 04:14 UTC): 10694 raw candidates, 35 queued, 10600 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4905 | 3679 | 1226 |
| FR | 4295 | 2077 | 2218 |
| CN | 1455 | 162 | 1293 |
| JP | 1048 | 310 | 738 |
| IN | 1035 | 594 | 441 |
| ID | 821 | 500 | 321 |
| AU | 779 | 575 | 204 |
| DE | 668 | 375 | 293 |
| RU | 656 | 265 | 391 |
| BR | 648 | 341 | 307 |
| UA | 597 | 263 | 334 |
| PL | 499 | 187 | 312 |
| ES | 424 | 272 | 152 |
| GB | 409 | 234 | 175 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14679 |
| `unreachable-dns` | 3689 |
| `fetch-error:ConnectTimeout` | 1725 |
| `low-confidence:http-2xx-html` | 1451 |
| `fetch-error:ConnectionError` | 1418 |
| `fetch-error:SSLError` | 1194 |
| `http-403` | 1154 |
| `empty-body` | 258 |
| `http-500` | 164 |
| `fetch-error:ReadTimeout` | 151 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **4097** (15%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3689**
- Moved pointers (old domain → new): **1139**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1455 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 310/1048 (30%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/172 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
