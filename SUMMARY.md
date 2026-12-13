# Edu-Domains — Run Summary

_Generated 2026-12-13 12:21 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **27388** across **208** countries
- Active: **14648** (53%) · Inaccessible: **12740** (47%)
- Pending queue: **39** unvalidated candidates
- Known registration age: **11997** domains (median 20 yrs)

## Last runs

- Verify (2026-12-13 07:39 UTC): validated 62, +24 Active, re-verified 15, pending left 0
- Curate (2026-12-13 12:21 UTC): 10711 raw candidates, 39 queued, 10613 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4903 | 3677 | 1226 |
| FR | 4280 | 2067 | 2213 |
| CN | 1454 | 162 | 1292 |
| JP | 1044 | 308 | 736 |
| IN | 1032 | 592 | 440 |
| ID | 820 | 500 | 320 |
| AU | 779 | 575 | 204 |
| DE | 667 | 374 | 293 |
| RU | 656 | 265 | 391 |
| BR | 648 | 341 | 307 |
| UA | 597 | 263 | 334 |
| PL | 499 | 187 | 312 |
| ES | 424 | 272 | 152 |
| GB | 409 | 234 | 175 |
| KR | 377 | 110 | 267 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14653 |
| `unreachable-dns` | 3685 |
| `fetch-error:ConnectTimeout` | 1723 |
| `low-confidence:http-2xx-html` | 1449 |
| `fetch-error:ConnectionError` | 1417 |
| `fetch-error:SSLError` | 1193 |
| `http-403` | 1154 |
| `empty-body` | 258 |
| `http-500` | 163 |
| `fetch-error:ReadTimeout` | 151 |
| `http-404` | 107 |
| `http-503` | 63 |

## Freshness

- Verified in last 30 days: **4300** (16%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3685**
- Moved pointers (old domain → new): **1137**

## Alerts

- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 162/1454 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/18 (22%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 308/1044 (30%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 110/377 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/15 (27%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/172 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 301 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
