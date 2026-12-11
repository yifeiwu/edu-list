# Edu-Domains — Run Summary

_Generated 2026-12-11 14:10 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27264** across **208** countries
- Active: **14580** (53%) · Inaccessible: **12684** (47%)
- Pending queue: **34** unvalidated candidates
- Known registration age: **11937** domains (median 20 yrs)

## Last runs

- Verify (2026-12-11 09:48 UTC): validated 52, +11 Active, re-verified 15, pending left 0
- Curate (2026-12-11 14:10 UTC): 10699 raw candidates, 34 queued, 10610 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4899 | 3674 | 1225 |
| FR | 4230 | 2039 | 2191 |
| CN | 1453 | 162 | 1291 |
| IN | 1029 | 592 | 437 |
| JP | 1027 | 303 | 724 |
| ID | 800 | 486 | 314 |
| AU | 779 | 575 | 204 |
| DE | 667 | 374 | 293 |
| RU | 656 | 265 | 391 |
| BR | 644 | 339 | 305 |
| UA | 596 | 262 | 334 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 406 | 232 | 174 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14585 |
| `unreachable-dns` | 3669 |
| `fetch-error:ConnectTimeout` | 1715 |
| `low-confidence:http-2xx-html` | 1439 |
| `fetch-error:ConnectionError` | 1410 |
| `fetch-error:SSLError` | 1189 |
| `http-403` | 1149 |
| `empty-body` | 258 |
| `http-500` | 163 |
| `fetch-error:ReadTimeout` | 150 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **4496** (16%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3669**
- Moved pointers (old domain → new): **1132**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1453 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 303/1027 (30%) — check for blocks/stale sources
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
