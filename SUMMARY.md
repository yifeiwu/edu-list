# Edu-Domains — Run Summary

_Generated 2026-12-22 07:08 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28499** across **210** countries
- Active: **15279** (54%) · Inaccessible: **13220** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12398** domains (median 20 yrs)

## Last runs

- Verify (2026-12-22 07:08 UTC): validated 60, +31 Active, re-verified 15, pending left 0
- Curate (2026-12-22 03:07 UTC): 10711 raw candidates, 45 queued, 10607 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5034 | 3755 | 1279 |
| FR | 4544 | 2205 | 2339 |
| CN | 1486 | 164 | 1322 |
| JP | 1100 | 321 | 779 |
| IN | 1076 | 630 | 446 |
| ID | 841 | 516 | 325 |
| AU | 789 | 583 | 206 |
| DE | 778 | 453 | 325 |
| RU | 672 | 273 | 399 |
| BR | 663 | 350 | 313 |
| UA | 604 | 267 | 337 |
| PL | 501 | 187 | 314 |
| ES | 426 | 274 | 152 |
| GB | 418 | 238 | 180 |
| MX | 406 | 222 | 184 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15284 |
| `unreachable-dns` | 3786 |
| `fetch-error:ConnectTimeout` | 1803 |
| `low-confidence:http-2xx-html` | 1533 |
| `fetch-error:ConnectionError` | 1473 |
| `fetch-error:SSLError` | 1210 |
| `http-403` | 1201 |
| `empty-body` | 270 |
| `http-500` | 171 |
| `fetch-error:ReadTimeout` | 157 |
| `http-404` | 109 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4180** (15%)
- Older than 90 days: **635** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3786**
- Moved pointers (old domain → new): **1185**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1486 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 321/1100 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 28/176 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 300 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
