# Edu-Domains — Run Summary

_Generated 2026-12-30 21:54 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29566** across **210** countries
- Active: **15832** (54%) · Inaccessible: **13734** (46%)
- Pending queue: **35** unvalidated candidates
- Known registration age: **12800** domains (median 20 yrs)

## Last runs

- Verify (2026-12-30 18:48 UTC): validated 52, +13 Active, re-verified 15, pending left 0
- Curate (2026-12-30 21:54 UTC): 10699 raw candidates, 35 queued, 52 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5109 | 3801 | 1308 |
| FR | 4779 | 2311 | 2468 |
| CN | 1518 | 168 | 1350 |
| IN | 1161 | 692 | 469 |
| JP | 1117 | 325 | 792 |
| ID | 869 | 532 | 337 |
| AU | 802 | 591 | 211 |
| DE | 801 | 463 | 338 |
| RU | 687 | 282 | 405 |
| BR | 686 | 363 | 323 |
| UA | 614 | 272 | 342 |
| PL | 507 | 188 | 319 |
| GB | 444 | 257 | 187 |
| ES | 434 | 277 | 157 |
| MX | 424 | 230 | 194 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15837 |
| `unreachable-dns` | 3868 |
| `fetch-error:ConnectTimeout` | 1889 |
| `low-confidence:http-2xx-html` | 1655 |
| `fetch-error:ConnectionError` | 1536 |
| `fetch-error:SSLError` | 1243 |
| `http-403` | 1242 |
| `empty-body` | 279 |
| `http-500` | 176 |
| `fetch-error:ReadTimeout` | 158 |
| `http-404` | 116 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4698** (16%)
- Older than 90 days: **3942** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3868**
- Moved pointers (old domain → new): **1235**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 168/1518 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 325/1117 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/378 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/180 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 299 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
