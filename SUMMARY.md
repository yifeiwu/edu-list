# Edu-Domains — Run Summary

_Generated 2026-12-19 00:17 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27985** across **209** countries
- Active: **14964** (53%) · Inaccessible: **13021** (47%)
- Pending queue: **41** unvalidated candidates
- Known registration age: **12203** domains (median 20 yrs)

## Last runs

- Verify (2026-12-18 21:14 UTC): validated 62, +26 Active, re-verified 15, pending left 0
- Curate (2026-12-19 00:17 UTC): 10711 raw candidates, 41 queued, 10614 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4949 | 3710 | 1239 |
| FR | 4421 | 2131 | 2290 |
| CN | 1475 | 164 | 1311 |
| JP | 1092 | 319 | 773 |
| IN | 1047 | 611 | 436 |
| ID | 836 | 511 | 325 |
| AU | 785 | 581 | 204 |
| DE | 736 | 422 | 314 |
| RU | 665 | 269 | 396 |
| BR | 658 | 346 | 312 |
| UA | 598 | 263 | 335 |
| PL | 500 | 187 | 313 |
| ES | 426 | 274 | 152 |
| GB | 415 | 237 | 178 |
| MX | 387 | 210 | 177 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14969 |
| `unreachable-dns` | 3750 |
| `fetch-error:ConnectTimeout` | 1770 |
| `low-confidence:http-2xx-html` | 1492 |
| `fetch-error:ConnectionError` | 1454 |
| `fetch-error:SSLError` | 1203 |
| `http-403` | 1177 |
| `empty-body` | 262 |
| `http-500` | 171 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 107 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **3855** (14%)
- Older than 90 days: **193** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3750**
- Moved pointers (old domain → new): **1164**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1475 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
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
