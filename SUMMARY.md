# Edu-Domains — Run Summary

_Generated 2026-12-24 00:01 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28669** across **210** countries
- Active: **15369** (54%) · Inaccessible: **13300** (46%)
- Pending queue: **39** unvalidated candidates
- Known registration age: **12453** domains (median 20 yrs)

## Last runs

- Verify (2026-12-23 21:25 UTC): validated 36, +11 Active, re-verified 15, pending left 0
- Curate (2026-12-24 00:01 UTC): 10708 raw candidates, 39 queued, 10602 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5039 | 3758 | 1281 |
| FR | 4600 | 2231 | 2369 |
| CN | 1488 | 164 | 1324 |
| JP | 1101 | 321 | 780 |
| IN | 1086 | 640 | 446 |
| ID | 844 | 522 | 322 |
| AU | 794 | 587 | 207 |
| DE | 793 | 457 | 336 |
| RU | 674 | 274 | 400 |
| BR | 667 | 353 | 314 |
| UA | 605 | 267 | 338 |
| PL | 505 | 187 | 318 |
| ES | 427 | 275 | 152 |
| GB | 418 | 238 | 180 |
| MX | 410 | 224 | 186 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15374 |
| `unreachable-dns` | 3794 |
| `fetch-error:ConnectTimeout` | 1820 |
| `low-confidence:http-2xx-html` | 1553 |
| `fetch-error:ConnectionError` | 1485 |
| `fetch-error:SSLError` | 1220 |
| `http-403` | 1202 |
| `empty-body` | 269 |
| `http-500` | 173 |
| `fetch-error:ReadTimeout` | 156 |
| `http-404` | 109 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4198** (15%)
- Older than 90 days: **891** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3794**
- Moved pointers (old domain → new): **1191**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CD`: low Active rate 10/34 (29%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1488 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 321/1101 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 28/176 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 299 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
