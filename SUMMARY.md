# Edu-Domains — Run Summary

_Generated 2026-12-17 23:26 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27764** across **208** countries
- Active: **14843** (53%) · Inaccessible: **12921** (47%)
- Pending queue: **45** unvalidated candidates
- Known registration age: **12122** domains (median 20 yrs)

## Last runs

- Verify (2026-12-17 20:40 UTC): validated 59, +28 Active, re-verified 15, pending left 0
- Curate (2026-12-17 23:26 UTC): 10695 raw candidates, 45 queued, 47 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4918 | 3688 | 1230 |
| FR | 4373 | 2112 | 2261 |
| CN | 1464 | 163 | 1301 |
| JP | 1091 | 319 | 772 |
| IN | 1037 | 601 | 436 |
| ID | 833 | 509 | 324 |
| AU | 784 | 580 | 204 |
| DE | 697 | 395 | 302 |
| RU | 664 | 268 | 396 |
| BR | 658 | 345 | 313 |
| UA | 598 | 263 | 335 |
| PL | 500 | 187 | 313 |
| ES | 424 | 272 | 152 |
| GB | 415 | 237 | 178 |
| MX | 379 | 204 | 175 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14848 |
| `unreachable-dns` | 3737 |
| `fetch-error:ConnectTimeout` | 1759 |
| `low-confidence:http-2xx-html` | 1472 |
| `fetch-error:ConnectionError` | 1441 |
| `fetch-error:SSLError` | 1195 |
| `http-403` | 1164 |
| `empty-body` | 260 |
| `http-500` | 168 |
| `fetch-error:ReadTimeout` | 153 |
| `http-404` | 107 |
| `http-503` | 64 |

## Freshness

- Verified in last 30 days: **3879** (14%)
- Older than 90 days: **57** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3737**
- Moved pointers (old domain → new): **1155**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 163/1464 (11%) — check for blocks/stale sources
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
- ⚠ `XX`: 300 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
