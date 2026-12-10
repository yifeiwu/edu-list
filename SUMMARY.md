# Edu-Domains — Run Summary

_Generated 2026-12-10 06:37 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27188** across **208** countries
- Active: **14552** (54%) · Inaccessible: **12636** (46%)
- Pending queue: **39** unvalidated candidates
- Known registration age: **11915** domains (median 20 yrs)

## Last runs

- Verify (2026-12-10 03:53 UTC): validated 58, +22 Active, re-verified 15, pending left 0
- Curate (2026-12-10 06:37 UTC): 10700 raw candidates, 39 queued, 10608 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4897 | 3672 | 1225 |
| FR | 4204 | 2028 | 2176 |
| CN | 1453 | 162 | 1291 |
| IN | 1027 | 592 | 435 |
| JP | 1001 | 295 | 706 |
| ID | 800 | 486 | 314 |
| AU | 779 | 575 | 204 |
| DE | 667 | 374 | 293 |
| RU | 656 | 265 | 391 |
| BR | 644 | 339 | 305 |
| UA | 594 | 261 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 406 | 232 | 174 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14557 |
| `unreachable-dns` | 3654 |
| `fetch-error:ConnectTimeout` | 1707 |
| `low-confidence:http-2xx-html` | 1430 |
| `fetch-error:ConnectionError` | 1406 |
| `fetch-error:SSLError` | 1187 |
| `http-403` | 1148 |
| `empty-body` | 257 |
| `http-500` | 163 |
| `fetch-error:ReadTimeout` | 150 |
| `http-404` | 106 |
| `http-503` | 62 |

## Freshness

- Verified in last 30 days: **4600** (17%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3654**
- Moved pointers (old domain → new): **1127**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1453 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 295/1001 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/171 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
