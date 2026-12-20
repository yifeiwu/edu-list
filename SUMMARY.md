# Edu-Domains — Run Summary

_Generated 2026-12-20 04:10 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28215** across **210** countries
- Active: **15109** (54%) · Inaccessible: **13106** (46%)
- Pending queue: **31** unvalidated candidates
- Known registration age: **12299** domains (median 20 yrs)

## Last runs

- Verify (2026-12-20 01:58 UTC): validated 37, +12 Active, re-verified 15, pending left 0
- Curate (2026-12-20 04:10 UTC): 10696 raw candidates, 31 queued, 10612 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5000 | 3737 | 1263 |
| FR | 4468 | 2158 | 2310 |
| CN | 1477 | 164 | 1313 |
| JP | 1098 | 321 | 777 |
| IN | 1059 | 620 | 439 |
| ID | 840 | 513 | 327 |
| AU | 786 | 582 | 204 |
| DE | 768 | 446 | 322 |
| RU | 669 | 271 | 398 |
| BR | 659 | 347 | 312 |
| UA | 602 | 266 | 336 |
| PL | 500 | 187 | 313 |
| ES | 426 | 274 | 152 |
| GB | 417 | 237 | 180 |
| MX | 398 | 218 | 180 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15114 |
| `unreachable-dns` | 3763 |
| `fetch-error:ConnectTimeout` | 1787 |
| `low-confidence:http-2xx-html` | 1506 |
| `fetch-error:ConnectionError` | 1462 |
| `fetch-error:SSLError` | 1205 |
| `http-403` | 1188 |
| `empty-body` | 263 |
| `http-500` | 171 |
| `fetch-error:ReadTimeout` | 156 |
| `http-404` | 110 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4078** (14%)
- Older than 90 days: **294** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3763**
- Moved pointers (old domain → new): **1176**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1477 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 1/6 (17%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 321/1098 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/173 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 300 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
