# Edu-Domains — Run Summary

_Generated 2026-12-06 03:45 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26844** across **208** countries
- Active: **14375** (54%) · Inaccessible: **12469** (46%)
- Pending queue: **45** unvalidated candidates
- Known registration age: **11772** domains (median 20 yrs)

## Last runs

- Verify (2026-12-05 22:58 UTC): validated 61, +23 Active, re-verified 15, pending left 0
- Curate (2026-12-06 03:45 UTC): 10707 raw candidates, 45 queued, 10609 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4868 | 3659 | 1209 |
| FR | 4074 | 1960 | 2114 |
| CN | 1441 | 161 | 1280 |
| IN | 1009 | 580 | 429 |
| JP | 988 | 289 | 699 |
| ID | 792 | 483 | 309 |
| AU | 772 | 569 | 203 |
| DE | 663 | 378 | 285 |
| RU | 646 | 260 | 386 |
| BR | 640 | 336 | 304 |
| UA | 589 | 256 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 398 | 227 | 171 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14380 |
| `unreachable-dns` | 3625 |
| `fetch-error:ConnectTimeout` | 1678 |
| `low-confidence:http-2xx-html` | 1403 |
| `fetch-error:ConnectionError` | 1383 |
| `fetch-error:SSLError` | 1171 |
| `http-403` | 1137 |
| `empty-body` | 251 |
| `http-500` | 159 |
| `fetch-error:ReadTimeout` | 148 |
| `http-404` | 104 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **4886** (18%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3625**
- Moved pointers (old domain → new): **1114**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 161/1441 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 289/988 (29%) — check for blocks/stale sources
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
