# Edu-Domains — Run Summary

_Generated 2026-12-23 19:53 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28648** across **210** countries
- Active: **15356** (54%) · Inaccessible: **13292** (46%)
- Pending queue: **21** unvalidated candidates
- Known registration age: **12446** domains (median 20 yrs)

## Last runs

- Verify (2026-12-23 15:54 UTC): validated 48, +15 Active, re-verified 15, pending left 0
- Curate (2026-12-23 19:53 UTC): 10692 raw candidates, 21 queued, 75 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5038 | 3757 | 1281 |
| FR | 4588 | 2225 | 2363 |
| CN | 1488 | 164 | 1324 |
| JP | 1101 | 321 | 780 |
| IN | 1086 | 640 | 446 |
| ID | 844 | 520 | 324 |
| AU | 794 | 587 | 207 |
| DE | 792 | 457 | 335 |
| RU | 673 | 273 | 400 |
| BR | 667 | 353 | 314 |
| UA | 605 | 267 | 338 |
| PL | 503 | 187 | 316 |
| ES | 426 | 274 | 152 |
| GB | 418 | 238 | 180 |
| MX | 410 | 224 | 186 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15361 |
| `unreachable-dns` | 3794 |
| `fetch-error:ConnectTimeout` | 1818 |
| `low-confidence:http-2xx-html` | 1551 |
| `fetch-error:ConnectionError` | 1482 |
| `fetch-error:SSLError` | 1218 |
| `http-403` | 1203 |
| `empty-body` | 269 |
| `http-500` | 173 |
| `fetch-error:ReadTimeout` | 156 |
| `http-404` | 109 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4279** (15%)
- Older than 90 days: **780** (oldest check 2026-09-16)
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
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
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
