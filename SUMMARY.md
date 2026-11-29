# Edu-Domains — Run Summary

_Generated 2026-11-29 10:25 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26329** across **207** countries
- Active: **14092** (54%) · Inaccessible: **12237** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **11551** domains (median 20 yrs)

## Last runs

- Verify (2026-11-29 10:25 UTC): validated 58, +26 Active, re-verified 15, pending left 0
- Curate (2026-11-29 03:35 UTC): 10704 raw candidates, 42 queued, 10607 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4820 | 3631 | 1189 |
| FR | 3924 | 1890 | 2034 |
| CN | 1422 | 158 | 1264 |
| JP | 985 | 286 | 699 |
| IN | 981 | 560 | 421 |
| ID | 789 | 481 | 308 |
| AU | 765 | 564 | 201 |
| DE | 652 | 369 | 283 |
| RU | 643 | 260 | 383 |
| BR | 634 | 330 | 304 |
| UA | 588 | 255 | 333 |
| PL | 497 | 186 | 311 |
| ES | 422 | 270 | 152 |
| GB | 384 | 217 | 167 |
| KR | 353 | 100 | 253 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14097 |
| `unreachable-dns` | 3577 |
| `fetch-error:ConnectTimeout` | 1647 |
| `low-confidence:http-2xx-html` | 1353 |
| `fetch-error:ConnectionError` | 1348 |
| `fetch-error:SSLError` | 1155 |
| `http-403` | 1129 |
| `empty-body` | 248 |
| `http-500` | 155 |
| `fetch-error:ReadTimeout` | 145 |
| `http-404` | 103 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **5766** (22%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3577**
- Moved pointers (old domain → new): **1083**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 158/1422 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 286/985 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 100/353 (28%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/14 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/5 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/164 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 305 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
