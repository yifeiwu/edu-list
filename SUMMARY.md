# Edu-Domains — Run Summary

_Generated 2026-12-09 12:49 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27145** across **208** countries
- Active: **14532** (54%) · Inaccessible: **12613** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **11889** domains (median 20 yrs)

## Last runs

- Verify (2026-12-09 12:49 UTC): validated 49, +17 Active, re-verified 15, pending left 0
- Curate (2026-12-09 02:22 UTC): 10707 raw candidates, 31 queued, 10619 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4890 | 3669 | 1221 |
| FR | 4188 | 2019 | 2169 |
| CN | 1453 | 162 | 1291 |
| IN | 1024 | 589 | 435 |
| JP | 1001 | 295 | 706 |
| ID | 798 | 485 | 313 |
| AU | 778 | 574 | 204 |
| DE | 666 | 376 | 290 |
| RU | 656 | 265 | 391 |
| BR | 644 | 339 | 305 |
| UA | 594 | 261 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 406 | 232 | 174 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14537 |
| `unreachable-dns` | 3651 |
| `fetch-error:ConnectTimeout` | 1702 |
| `low-confidence:http-2xx-html` | 1424 |
| `fetch-error:ConnectionError` | 1403 |
| `fetch-error:SSLError` | 1187 |
| `http-403` | 1146 |
| `empty-body` | 256 |
| `http-500` | 163 |
| `fetch-error:ReadTimeout` | 149 |
| `http-404` | 106 |
| `http-503` | 61 |

## Freshness

- Verified in last 30 days: **4699** (17%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3651**
- Moved pointers (old domain → new): **1126**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1453 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 295/1001 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/170 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
