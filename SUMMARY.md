# Edu-Domains — Run Summary

_Generated 2026-12-17 19:36 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27720** across **208** countries
- Active: **14815** (53%) · Inaccessible: **12905** (47%)
- Pending queue: **43** unvalidated candidates
- Known registration age: **12096** domains (median 20 yrs)

## Last runs

- Verify (2026-12-17 16:19 UTC): validated 59, +17 Active, re-verified 15, pending left 0
- Curate (2026-12-17 19:36 UTC): 10711 raw candidates, 43 queued, 59 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4915 | 3685 | 1230 |
| FR | 4366 | 2106 | 2260 |
| CN | 1463 | 163 | 1300 |
| JP | 1091 | 319 | 772 |
| IN | 1037 | 601 | 436 |
| ID | 831 | 508 | 323 |
| AU | 783 | 579 | 204 |
| DE | 690 | 390 | 300 |
| RU | 662 | 267 | 395 |
| BR | 655 | 343 | 312 |
| UA | 598 | 263 | 335 |
| PL | 500 | 187 | 313 |
| ES | 424 | 272 | 152 |
| GB | 414 | 236 | 178 |
| MX | 379 | 204 | 175 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14820 |
| `unreachable-dns` | 3736 |
| `fetch-error:ConnectTimeout` | 1760 |
| `low-confidence:http-2xx-html` | 1470 |
| `fetch-error:ConnectionError` | 1438 |
| `fetch-error:SSLError` | 1194 |
| `http-403` | 1161 |
| `empty-body` | 259 |
| `http-500` | 167 |
| `fetch-error:ReadTimeout` | 152 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **3820** (14%)
- Older than 90 days: **57** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3736**
- Moved pointers (old domain → new): **1152**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 163/1463 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 319/1091 (29%) — check for blocks/stale sources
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
