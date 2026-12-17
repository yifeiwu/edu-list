# Edu-Domains — Run Summary

_Generated 2026-12-17 14:07 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27676** across **208** countries
- Active: **14798** (53%) · Inaccessible: **12878** (47%)
- Pending queue: **38** unvalidated candidates
- Known registration age: **12083** domains (median 20 yrs)

## Last runs

- Verify (2026-12-17 09:50 UTC): validated 43, +16 Active, re-verified 15, pending left 0
- Curate (2026-12-17 14:07 UTC): 10698 raw candidates, 38 queued, 47 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4914 | 3685 | 1229 |
| FR | 4352 | 2104 | 2248 |
| CN | 1463 | 163 | 1300 |
| JP | 1091 | 319 | 772 |
| IN | 1035 | 600 | 435 |
| ID | 829 | 507 | 322 |
| AU | 782 | 578 | 204 |
| DE | 680 | 383 | 297 |
| RU | 662 | 267 | 395 |
| BR | 654 | 343 | 311 |
| UA | 597 | 263 | 334 |
| PL | 500 | 187 | 313 |
| ES | 424 | 272 | 152 |
| GB | 414 | 236 | 178 |
| MX | 379 | 204 | 175 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14803 |
| `unreachable-dns` | 3731 |
| `fetch-error:ConnectTimeout` | 1751 |
| `low-confidence:http-2xx-html` | 1470 |
| `fetch-error:ConnectionError` | 1433 |
| `fetch-error:SSLError` | 1194 |
| `http-403` | 1159 |
| `empty-body` | 258 |
| `http-500` | 167 |
| `fetch-error:ReadTimeout` | 152 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **3761** (14%)
- Older than 90 days: **57** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3731**
- Moved pointers (old domain → new): **1146**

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
