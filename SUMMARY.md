# Edu-Domains — Run Summary

_Generated 2026-12-04 08:28 UTC. Full per-country table: [data/countries/INDEX.md](data/countries/INDEX.md)._

## Totals

- Domains tracked: **26659** across **208** countries
- Active: **14273** (54%) · Inaccessible: **12386** (46%)
- Pending queue: **0** unvalidated candidates
- Known registration age: **11678** domains (median 20 yrs)

## Last runs

- Verify (2026-12-04 08:28 UTC): validated 55, +19 Active, re-verified 15, pending left 0
- Curate (2026-12-04 05:47 UTC): 10709 raw candidates, 38 queued, 10620 re-cited

## Countries (top 15 by size)

| country | total | Active | Inaccessible |
|---|---|---|---|
| US | 4850 | 3648 | 1202 |
| FR | 4000 | 1920 | 2080 |
| CN | 1432 | 160 | 1272 |
| IN | 996 | 570 | 426 |
| JP | 985 | 286 | 699 |
| ID | 792 | 483 | 309 |
| AU | 771 | 568 | 203 |
| DE | 662 | 377 | 285 |
| RU | 645 | 260 | 385 |
| BR | 638 | 334 | 304 |
| UA | 589 | 256 | 333 |
| PL | 498 | 187 | 311 |
| ES | 423 | 271 | 152 |
| GB | 392 | 223 | 169 |
| KR | 373 | 109 | 264 |

## Validation signals (reasons in state detail)

| reason | count |
|---|---|
| `http-2xx-html` | 14278 |
| `unreachable-dns` | 3609 |
| `fetch-error:ConnectTimeout` | 1673 |
| `low-confidence:http-2xx-html` | 1388 |
| `fetch-error:ConnectionError` | 1367 |
| `fetch-error:SSLError` | 1164 |
| `http-403` | 1137 |
| `empty-body` | 248 |
| `http-500` | 156 |
| `fetch-error:ReadTimeout` | 146 |
| `http-404` | 103 |
| `http-503` | 60 |

## Freshness

- Verified in last 30 days: **4901** (18%)
- Older than 90 days: **0** (oldest check 2026-09-16)
- Archived chronic failures (re-check paused): **4**
- Retired, no DNS record (`unreachable-dns`): **3609**
- Moved pointers (old domain → new): **1101**

## Alerts

- ⚠ `AO`: low Active rate 5/17 (29%) — check for blocks/stale sources
- ⚠ `BI`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `CN`: low Active rate 160/1432 (11%) — check for blocks/stale sources
- ⚠ `CU`: low Active rate 4/17 (24%) — check for blocks/stale sources
- ⚠ `GA`: low Active rate 3/11 (27%) — check for blocks/stale sources
- ⚠ `GN`: low Active rate 2/11 (18%) — check for blocks/stale sources
- ⚠ `JP`: low Active rate 286/985 (29%) — check for blocks/stale sources
- ⚠ `KR`: low Active rate 109/373 (29%) — check for blocks/stale sources
- ⚠ `MG`: low Active rate 4/14 (29%) — check for blocks/stale sources
- ⚠ `NA`: low Active rate 2/7 (29%) — check for blocks/stale sources
- ⚠ `SS`: low Active rate 0/6 (0%) — check for blocks/stale sources
- ⚠ `TW`: low Active rate 27/165 (16%) — check for blocks/stale sources
- ⚠ `VA`: low Active rate 2/8 (25%) — check for blocks/stale sources
- ⚠ `XX`: 303 unmapped countries — expand `suffix_country` or fix source ISO

## Pipelines

- Curate hourly at :00 UTC (`src/curate.py`): upstream discovery → `state/pending.json`.
- Verify every 30 min at :15/:45 UTC (`src/verify.py`): homepage checks + registration age → `data/countries/*.csv`.
- Schema: `school_name,web_domain,type,last_visited,status,sources,years_registered,confidence,reason,final_domain,language`.
- `status` is Active only on final HTTP 2xx + HTML + confidence with valid TLS; any non-2xx or TLS error is Inaccessible. `years_registered` is informational and never gates status.
