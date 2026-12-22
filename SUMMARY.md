# Edu-Domains — Run Summary

_Generated 2026-12-22 03:07 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28454** across **210** countries
- Active: **15245** (54%) · Inaccessible: **13209** (46%)
- Pending queue: **45** unvalidated candidates
- Known registration age: **12388** domains (median 20 yrs)

## Last runs

- Verify (2026-12-22 00:37 UTC): validated 54, +17 Active, re-verified 15, pending left 0
- Curate (2026-12-22 03:07 UTC): 10711 raw candidates, 45 queued, 10607 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5031 | 3754 | 1277 |
| FR | 4528 | 2190 | 2338 |
| CN | 1485 | 164 | 1321 |
| JP | 1099 | 321 | 778 |
| IN | 1074 | 629 | 445 |
| ID | 841 | 516 | 325 |
| AU | 789 | 583 | 206 |
| DE | 778 | 453 | 325 |
| RU | 672 | 273 | 399 |
| BR | 663 | 350 | 313 |
| UA | 604 | 267 | 337 |
| PL | 501 | 187 | 314 |
| ES | 426 | 274 | 152 |
| GB | 418 | 238 | 180 |
| MX | 404 | 221 | 183 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15250 |
| `unreachable-dns` | 3783 |
| `fetch-error:ConnectTimeout` | 1800 |
| `low-confidence:http-2xx-html` | 1528 |
| `fetch-error:ConnectionError` | 1472 |
| `fetch-error:SSLError` | 1211 |
| `http-403` | 1201 |
| `empty-body` | 270 |
| `http-500` | 171 |
| `fetch-error:ReadTimeout` | 157 |
| `http-404` | 109 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4120** (14%)
- Older than 90 days: **635** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3783**
- Moved pointers (old domain → new): **1185**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1485 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 321/1099 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 28/174 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 300 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
