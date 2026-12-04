# Edu-Domains — Run Summary

_Generated 2026-12-04 22:23 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26691** across **208** countries
- Active: **14292** (54%) · Inaccessible: **12399** (46%)
- Pending queue: **22** unvalidated candidates
- Known registration age: **11695** domains (median 20 yrs)

## Last runs

- Verify (2026-12-04 17:29 UTC): validated 47, +18 Active, re-verified 15, pending left 0
- Curate (2026-12-04 22:23 UTC): 10688 raw candidates, 22 queued, 63 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4854 | 3650 | 1204 |
| FR | 4005 | 1925 | 2080 |
| CN | 1432 | 160 | 1272 |
| IN | 998 | 570 | 428 |
| JP | 986 | 287 | 699 |
| ID | 792 | 483 | 309 |
| AU | 771 | 568 | 203 |
| DE | 662 | 377 | 285 |
| RU | 645 | 260 | 385 |
| BR | 638 | 334 | 304 |
| UA | 589 | 256 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 392 | 223 | 169 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14297 |
| `unreachable-dns` | 3611 |
| `fetch-error:ConnectTimeout` | 1672 |
| `low-confidence:http-2xx-html` | 1393 |
| `fetch-error:ConnectionError` | 1368 |
| `fetch-error:SSLError` | 1165 |
| `http-403` | 1136 |
| `empty-body` | 249 |
| `http-500` | 156 |
| `fetch-error:ReadTimeout` | 146 |
| `http-404` | 103 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **4948** (19%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3611**
- Moved pointers (old domain → new): **1106**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 160/1432 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 287/986 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/14 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/167 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 302 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
