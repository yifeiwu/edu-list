# Edu-Domains — Run Summary

_Generated 2026-12-24 02:01 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **28711** across **210** countries
- Active: **15392** (54%) · Inaccessible: **13319** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **12473** domains (median 20 yrs)

## Last runs

- Verify (2026-12-24 02:01 UTC): validated 57, +21 Active, re-verified 15, pending left 0
- Curate (2026-12-24 00:01 UTC): 10708 raw candidates, 39 queued, 10602 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5045 | 3762 | 1283 |
| FR | 4603 | 2233 | 2370 |
| CN | 1490 | 164 | 1326 |
| JP | 1101 | 321 | 780 |
| IN | 1091 | 643 | 448 |
| ID | 844 | 522 | 322 |
| DE | 795 | 457 | 338 |
| AU | 794 | 587 | 207 |
| RU | 674 | 274 | 400 |
| BR | 669 | 354 | 315 |
| UA | 606 | 267 | 339 |
| PL | 505 | 187 | 318 |
| ES | 429 | 276 | 153 |
| GB | 419 | 239 | 180 |
| MX | 410 | 224 | 186 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15397 |
| `unreachable-dns` | 3796 |
| `fetch-error:ConnectTimeout` | 1822 |
| `low-confidence:http-2xx-html` | 1559 |
| `fetch-error:ConnectionError` | 1487 |
| `fetch-error:SSLError` | 1221 |
| `http-403` | 1202 |
| `empty-body` | 269 |
| `http-500` | 173 |
| `fetch-error:ReadTimeout` | 156 |
| `http-404` | 110 |
| `http-503` | 65 |

## Freshness

- Verified in last 30 days: **4255** (15%)
- Older than 90 days: **891** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3796**
- Moved pointers (old domain → new): **1196**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CD`: low Active rate 10/34 (29%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 164/1490 (11%) — check for blocks/stale sources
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
