# Edu-Domains — Run Summary

_Generated 2026-12-08 04:05 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27044** across **208** countries
- Active: **14488** (54%) · Inaccessible: **12556** (46%)
- Pending queue: **31** unvalidated candidates
- Known registration age: **11851** domains (median 20 yrs)

## Last runs

- Verify (2026-12-08 03:17 UTC): validated 60, +18 Active, re-verified 15, pending left 0
- Curate (2026-12-08 04:05 UTC): 10707 raw candidates, 31 queued, 10621 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4878 | 3663 | 1215 |
| FR | 4148 | 2000 | 2148 |
| CN | 1450 | 161 | 1289 |
| IN | 1021 | 588 | 433 |
| JP | 990 | 291 | 699 |
| ID | 797 | 485 | 312 |
| AU | 777 | 573 | 204 |
| DE | 665 | 377 | 288 |
| RU | 656 | 265 | 391 |
| BR | 644 | 339 | 305 |
| UA | 592 | 259 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 405 | 232 | 173 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14493 |
| `unreachable-dns` | 3639 |
| `fetch-error:ConnectTimeout` | 1697 |
| `low-confidence:http-2xx-html` | 1414 |
| `fetch-error:ConnectionError` | 1393 |
| `fetch-error:SSLError` | 1184 |
| `http-403` | 1144 |
| `empty-body` | 253 |
| `http-500` | 162 |
| `fetch-error:ReadTimeout` | 147 |
| `http-404` | 106 |
| `http-503` | 61 |

## Freshness

- Verified in last 30 days: **4755** (18%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3639**
- Moved pointers (old domain → new): **1119**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 161/1450 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 291/990 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/169 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
