# Edu-Domains — Run Summary

_Generated 2026-12-27 20:30 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29219** across **210** countries
- Active: **15641** (54%) · Inaccessible: **13578** (46%)
- Pending queue: **35** unvalidated candidates
- Known registration age: **12663** domains (median 20 yrs)

## Last runs

- Verify (2026-12-27 16:44 UTC): validated 50, +19 Active, re-verified 15, pending left 0
- Curate (2026-12-27 20:30 UTC): 10714 raw candidates, 35 queued, 68 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5085 | 3785 | 1300 |
| FR | 4700 | 2273 | 2427 |
| CN | 1506 | 167 | 1339 |
| IN | 1129 | 669 | 460 |
| JP | 1113 | 323 | 790 |
| ID | 859 | 528 | 331 |
| DE | 798 | 460 | 338 |
| AU | 796 | 588 | 208 |
| BR | 679 | 359 | 320 |
| RU | 679 | 278 | 401 |
| UA | 611 | 270 | 341 |
| PL | 506 | 188 | 318 |
| GB | 432 | 248 | 184 |
| ES | 430 | 276 | 154 |
| MX | 419 | 228 | 191 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15646 |
| `unreachable-dns` | 3842 |
| `fetch-error:ConnectTimeout` | 1865 |
| `low-confidence:http-2xx-html` | 1616 |
| `fetch-error:ConnectionError` | 1518 |
| `fetch-error:SSLError` | 1237 |
| `http-403` | 1229 |
| `empty-body` | 277 |
| `http-500` | 175 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 114 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4637** (16%)
- Older than 90 days: **2594** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3842**
- Moved pointers (old domain → new): **1218**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1506 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 323/1113 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/378 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/177 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
