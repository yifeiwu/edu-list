# Edu-Domains — Run Summary

_Generated 2026-11-30 10:39 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26455** across **208** countries
- Active: **14165** (54%) · Inaccessible: **12290** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **11603** domains (median 20 yrs)

## Last runs

- Verify (2026-11-30 10:39 UTC): validated 52, +21 Active, re-verified 15, pending left 0
- Curate (2026-11-30 03:13 UTC): 10704 raw candidates, 36 queued, 10614 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4828 | 3636 | 1192 |
| FR | 3955 | 1907 | 2048 |
| CN | 1423 | 158 | 1265 |
| IN | 991 | 566 | 425 |
| JP | 985 | 286 | 699 |
| ID | 790 | 481 | 309 |
| AU | 766 | 564 | 202 |
| DE | 652 | 369 | 283 |
| RU | 644 | 260 | 384 |
| BR | 636 | 332 | 304 |
| UA | 588 | 255 | 333 |
| PL | 497 | 186 | 311 |
| ES | 423 | 271 | 152 |
| GB | 387 | 219 | 168 |
| KR | 360 | 101 | 259 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14170 |
| `unreachable-dns` | 3584 |
| `fetch-error:ConnectTimeout` | 1652 |
| `low-confidence:http-2xx-html` | 1370 |
| `fetch-error:ConnectionError` | 1355 |
| `fetch-error:SSLError` | 1161 |
| `http-403` | 1136 |
| `empty-body` | 248 |
| `http-500` | 155 |
| `fetch-error:ReadTimeout` | 146 |
| `http-404` | 102 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **5638** (21%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3584**
- Moved pointers (old domain → new): **1087**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 158/1423 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 286/985 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 101/360 (28%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/14 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/5 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/164 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 303 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
