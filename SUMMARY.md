# Edu-Domains — Run Summary

_Generated 2026-12-05 07:49 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26750** across **208** countries
- Active: **14323** (54%) · Inaccessible: **12427** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **11722** domains (median 20 yrs)

## Last runs

- Verify (2026-12-05 07:49 UTC): validated 51, +19 Active, re-verified 15, pending left 0
- Curate (2026-12-05 04:09 UTC): 10710 raw candidates, 34 queued, 10620 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4859 | 3652 | 1207 |
| FR | 4033 | 1939 | 2094 |
| CN | 1435 | 161 | 1274 |
| IN | 1001 | 573 | 428 |
| JP | 988 | 289 | 699 |
| ID | 792 | 483 | 309 |
| AU | 771 | 568 | 203 |
| DE | 662 | 377 | 285 |
| RU | 646 | 260 | 386 |
| BR | 639 | 335 | 304 |
| UA | 589 | 256 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 393 | 223 | 170 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14328 |
| `unreachable-dns` | 3616 |
| `fetch-error:ConnectTimeout` | 1676 |
| `low-confidence:http-2xx-html` | 1398 |
| `fetch-error:ConnectionError` | 1372 |
| `fetch-error:SSLError` | 1169 |
| `http-403` | 1136 |
| `empty-body` | 250 |
| `http-500` | 156 |
| `fetch-error:ReadTimeout` | 146 |
| `http-404` | 103 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **4932** (18%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3616**
- Moved pointers (old domain → new): **1111**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 161/1435 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 289/988 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/167 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
