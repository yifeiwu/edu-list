# Edu-Domains — Run Summary

_Generated 2026-12-16 07:55 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27535** across **208** countries
- Active: **14728** (53%) · Inaccessible: **12807** (47%)
- Pending queue: **43** unvalidated candidates
- Known registration age: **12049** domains (median 20 yrs)

## Last runs

- Verify (2026-12-16 03:49 UTC): validated 50, +20 Active, re-verified 15, pending left 0
- Curate (2026-12-16 07:55 UTC): 10700 raw candidates, 43 queued, 10603 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4907 | 3680 | 1227 |
| FR | 4326 | 2093 | 2233 |
| CN | 1458 | 162 | 1296 |
| JP | 1048 | 310 | 738 |
| IN | 1035 | 595 | 440 |
| ID | 823 | 501 | 322 |
| AU | 779 | 575 | 204 |
| DE | 671 | 376 | 295 |
| RU | 660 | 267 | 393 |
| BR | 654 | 343 | 311 |
| UA | 597 | 263 | 334 |
| PL | 500 | 187 | 313 |
| ES | 424 | 272 | 152 |
| GB | 414 | 236 | 178 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14733 |
| `unreachable-dns` | 3702 |
| `fetch-error:ConnectTimeout` | 1737 |
| `low-confidence:http-2xx-html` | 1458 |
| `fetch-error:ConnectionError` | 1426 |
| `fetch-error:SSLError` | 1194 |
| `http-403` | 1159 |
| `empty-body` | 258 |
| `http-500` | 165 |
| `fetch-error:ReadTimeout` | 151 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **3744** (14%)
- Older than 90 days: **21** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3702**
- Moved pointers (old domain → new): **1142**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1458 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 310/1048 (30%) — check for blocks/stale sources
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
