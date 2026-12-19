# Edu-Domains — Run Summary

_Generated 2026-12-19 05:50 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28029** across **209** countries
- Active: **14987** (53%) · Inaccessible: **13042** (47%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12220** domains (median 20 yrs)

## Last runs

- Verify (2026-12-19 05:50 UTC): validated 62, +1 Active, re-verified 60, pending left 0
- Curate (2026-12-19 00:17 UTC): 10711 raw candidates, 41 queued, 10614 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4962 | 3714 | 1248 |
| FR | 4430 | 2136 | 2294 |
| CN | 1475 | 164 | 1311 |
| JP | 1092 | 319 | 773 |
| IN | 1049 | 612 | 437 |
| ID | 836 | 511 | 325 |
| AU | 785 | 581 | 204 |
| DE | 741 | 425 | 316 |
| RU | 665 | 269 | 396 |
| BR | 658 | 346 | 312 |
| UA | 599 | 263 | 336 |
| PL | 500 | 187 | 313 |
| ES | 426 | 274 | 152 |
| GB | 416 | 237 | 179 |
| MX | 387 | 210 | 177 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14992 |
| `unreachable-dns` | 3754 |
| `fetch-error:ConnectTimeout` | 1772 |
| `low-confidence:http-2xx-html` | 1493 |
| `fetch-error:ConnectionError` | 1456 |
| `fetch-error:SSLError` | 1205 |
| `http-403` | 1183 |
| `empty-body` | 262 |
| `http-500` | 171 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 107 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **3974** (14%)
- Older than 90 days: **193** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3754**
- Moved pointers (old domain → new): **1168**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1475 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 1/6 (17%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 319/1092 (29%) — check for blocks/stale sources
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
