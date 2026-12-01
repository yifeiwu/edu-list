# Edu-Domains — Run Summary

_Generated 2026-12-01 06:34 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26497** across **208** countries
- Active: **14190** (54%) · Inaccessible: **12307** (46%)
- Pending queue: **39** unvalidated candidates
- Known registration age: **11624** domains (median 20 yrs)

## Last runs

- Verify (2026-11-30 23:49 UTC): validated 57, +25 Active, re-verified 15, pending left 0
- Curate (2026-12-01 06:34 UTC): 10707 raw candidates, 39 queued, 10614 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4832 | 3638 | 1194 |
| FR | 3969 | 1913 | 2056 |
| CN | 1424 | 158 | 1266 |
| IN | 992 | 567 | 425 |
| JP | 985 | 286 | 699 |
| ID | 792 | 483 | 309 |
| AU | 766 | 564 | 202 |
| DE | 652 | 369 | 283 |
| RU | 645 | 260 | 385 |
| BR | 636 | 332 | 304 |
| UA | 588 | 255 | 333 |
| PL | 497 | 186 | 311 |
| ES | 423 | 271 | 152 |
| GB | 388 | 220 | 168 |
| KR | 363 | 103 | 260 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14195 |
| `unreachable-dns` | 3587 |
| `fetch-error:ConnectTimeout` | 1660 |
| `low-confidence:http-2xx-html` | 1371 |
| `fetch-error:ConnectionError` | 1357 |
| `fetch-error:SSLError` | 1162 |
| `http-403` | 1136 |
| `empty-body` | 248 |
| `http-500` | 155 |
| `fetch-error:ReadTimeout` | 146 |
| `http-404` | 102 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **5382** (20%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3587**
- Moved pointers (old domain → new): **1089**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 158/1424 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 286/985 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 103/363 (28%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/14 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/5 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/164 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 303 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
