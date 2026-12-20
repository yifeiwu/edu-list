# Edu-Domains — Run Summary

_Generated 2026-12-20 23:13 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28326** across **210** countries
- Active: **15177** (54%) · Inaccessible: **13149** (46%)
- Pending queue: **27** unvalidated candidates
- Known registration age: **12344** domains (median 20 yrs)

## Last runs

- Verify (2026-12-20 22:24 UTC): validated 39, +17 Active, re-verified 15, pending left 0
- Curate (2026-12-20 23:13 UTC): 10709 raw candidates, 27 queued, 76 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5018 | 3751 | 1267 |
| FR | 4498 | 2175 | 2323 |
| CN | 1482 | 164 | 1318 |
| JP | 1098 | 321 | 777 |
| IN | 1066 | 625 | 441 |
| ID | 841 | 514 | 327 |
| AU | 786 | 582 | 204 |
| DE | 778 | 453 | 325 |
| RU | 670 | 271 | 399 |
| BR | 662 | 350 | 312 |
| UA | 602 | 266 | 336 |
| PL | 501 | 187 | 314 |
| ES | 426 | 274 | 152 |
| GB | 418 | 238 | 180 |
| MX | 402 | 220 | 182 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15182 |
| `unreachable-dns` | 3774 |
| `fetch-error:ConnectTimeout` | 1796 |
| `low-confidence:http-2xx-html` | 1512 |
| `fetch-error:ConnectionError` | 1464 |
| `fetch-error:SSLError` | 1209 |
| `http-403` | 1191 |
| `empty-body` | 265 |
| `http-500` | 170 |
| `fetch-error:ReadTimeout` | 157 |
| `http-404` | 109 |
| `http-503` | 64 |

## Freshness

- Verified in last 30 days: **4249** (15%)
- Older than 90 days: **294** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3774**
- Moved pointers (old domain → new): **1183**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1482 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 1/6 (17%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 321/1098 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 28/174 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 300 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
