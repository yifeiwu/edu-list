# Edu-Domains — Run Summary

_Generated 2026-12-24 13:29 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28752** across **210** countries
- Active: **15416** (54%) · Inaccessible: **13336** (46%)
- Pending queue: **28** unvalidated candidates
- Known registration age: **12484** domains (median 20 yrs)

## Last runs

- Verify (2026-12-24 08:56 UTC): validated 56, +22 Active, re-verified 15, pending left 0
- Curate (2026-12-24 13:29 UTC): 10697 raw candidates, 28 queued, 52 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5046 | 3763 | 1283 |
| FR | 4611 | 2234 | 2377 |
| CN | 1492 | 164 | 1328 |
| JP | 1104 | 322 | 782 |
| IN | 1095 | 645 | 450 |
| ID | 846 | 526 | 320 |
| DE | 795 | 457 | 338 |
| AU | 794 | 587 | 207 |
| RU | 675 | 275 | 400 |
| BR | 670 | 355 | 315 |
| UA | 606 | 267 | 339 |
| PL | 505 | 187 | 318 |
| ES | 429 | 276 | 153 |
| GB | 419 | 239 | 180 |
| MX | 413 | 226 | 187 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15421 |
| `unreachable-dns` | 3803 |
| `fetch-error:ConnectTimeout` | 1825 |
| `low-confidence:http-2xx-html` | 1560 |
| `fetch-error:ConnectionError` | 1490 |
| `fetch-error:SSLError` | 1221 |
| `http-403` | 1205 |
| `empty-body` | 269 |
| `http-500` | 174 |
| `fetch-error:ReadTimeout` | 155 |
| `http-404` | 110 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4311** (15%)
- Older than 90 days: **891** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3803**
- Moved pointers (old domain → new): **1196**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CD`: low Active rate 10/34 (29%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1492 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 322/1104 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 28/176 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 298 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
