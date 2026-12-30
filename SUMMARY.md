# Edu-Domains — Run Summary

_Generated 2026-12-30 00:14 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **29476** across **210** countries
- Active: **15794** (54%) · Inaccessible: **13682** (46%)
- Pending queue: **25** unvalidated candidates
- Known registration age: **12764** domains (median 20 yrs)

## Last runs

- Verify (2026-12-29 23:39 UTC): validated 49, +19 Active, re-verified 15, pending left 0
- Curate (2026-12-30 00:14 UTC): 10698 raw candidates, 25 queued, 10613 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 5100 | 3797 | 1303 |
| FR | 4756 | 2300 | 2456 |
| CN | 1511 | 167 | 1344 |
| IN | 1156 | 689 | 467 |
| JP | 1116 | 325 | 791 |
| ID | 866 | 530 | 336 |
| AU | 801 | 590 | 211 |
| DE | 801 | 463 | 338 |
| BR | 682 | 361 | 321 |
| RU | 681 | 278 | 403 |
| UA | 614 | 272 | 342 |
| PL | 506 | 188 | 318 |
| GB | 440 | 255 | 185 |
| ES | 434 | 277 | 157 |
| MX | 423 | 230 | 193 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 15799 |
| `unreachable-dns` | 3858 |
| `fetch-error:ConnectTimeout` | 1882 |
| `low-confidence:http-2xx-html` | 1643 |
| `fetch-error:ConnectionError` | 1525 |
| `fetch-error:SSLError` | 1242 |
| `http-403` | 1239 |
| `empty-body` | 278 |
| `http-500` | 176 |
| `fetch-error:ReadTimeout` | 158 |
| `http-404` | 116 |
| `http-503` | 66 |

## Freshness

- Verified in last 30 days: **4563** (15%)
- Older than 90 days: **3987** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3858**
- Moved pointers (old domain → new): **1229**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 167/1511 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 5/20 (25%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 3/12 (25%) — check for blocks/stale sources
- ⚠ `GY`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `HT`: low Active rate 2/9 (22%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 325/1116 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 111/378 (29%) — check for blocks/stale sources
- ⚠ `MR`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TJ`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 29/178 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/10 (20%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
