# Edu-Domains — Run Summary

_Generated 2026-12-18 16:42 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27899** across **208** countries
- Active: **14915** (53%) · Inaccessible: **12984** (47%)
- Pending queue: **38** unvalidated candidates
- Known registration age: **12165** domains (median 20 yrs)

## Last runs

- Verify (2026-12-18 11:47 UTC): validated 58, +22 Active, re-verified 15, pending left 0
- Curate (2026-12-18 16:42 UTC): 10711 raw candidates, 38 queued, 56 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4929 | 3697 | 1232 |
| FR | 4407 | 2126 | 2281 |
| CN | 1473 | 164 | 1309 |
| JP | 1092 | 319 | 773 |
| IN | 1044 | 607 | 437 |
| ID | 834 | 510 | 324 |
| AU | 785 | 581 | 204 |
| DE | 720 | 410 | 310 |
| RU | 665 | 269 | 396 |
| BR | 658 | 346 | 312 |
| UA | 598 | 263 | 335 |
| PL | 500 | 187 | 313 |
| ES | 426 | 274 | 152 |
| GB | 415 | 237 | 178 |
| MX | 386 | 209 | 177 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14920 |
| `unreachable-dns` | 3745 |
| `fetch-error:ConnectTimeout` | 1768 |
| `low-confidence:http-2xx-html` | 1483 |
| `fetch-error:ConnectionError` | 1450 |
| `fetch-error:SSLError` | 1202 |
| `http-403` | 1167 |
| `empty-body` | 261 |
| `http-500` | 171 |
| `fetch-error:ReadTimeout` | 154 |
| `http-404` | 107 |
| `http-503` | 64 |

## Freshness

- Verified in last 30 days: **3904** (14%)
- Older than 90 days: **108** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3745**
- Moved pointers (old domain → new): **1163**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1473 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 319/1092 (29%) — check for blocks/stale sources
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
