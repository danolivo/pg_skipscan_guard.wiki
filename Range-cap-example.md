# Range cap: a nested loop that loses to a 1.2-million-row scan

This page backs the *Rule 2: range cap* section of the [README](https://github.com/danolivo/pg_skipscan_guard#rule-2-range-cap) with full plans, before and after. Everything below is synthetic and reproducible with the script on this page.

Environment: PostgreSQL 18.7 (REL_18_STABLE, assert-enabled `-O1` build), data in shared buffers, `max_parallel_workers_per_gather = 0`, default cost settings.

## Summary

| configuration | plan | estimated cost | time |
|---|---|--:|--:|
| stock PostgreSQL 18 | hash semi join over a bitmap scan of 1.2 M rows | 70 386 | 320 ms |
| stock, hash join / bitmap / seq scan disabled | nested loop, 141 probes into `reg2_3` | **450 386** (3 194 per probe) | **2.7 ms** |
| `pg_skipscan_guard`, rule 1 only | same as stock | 70 386 | 298 ms |
| `pg_skipscan_guard`, rules 1 and 2 | nested loop, 141 probes into `reg2_3` | **664** (4.62 per probe) | **1.7 ms** |

The nested loop is two orders of magnitude faster than the hash join, yet stock PostgreSQL 18 costs it six times higher.

## Why

PostgreSQL 18 turns `rtype = 3 OR rtype = 5` into `rtype = ANY('{3,5}')`. In the index `reg2_3 (part, dim, period, rtype, rid, line)` that clause comes after `period`, which has no qual, so it becomes a skip-scan key: the scan descends once per `period` value inside the `dim` group and probes the two `rtype` values.

`btcostestimate()` takes the number of `period` values from the table-wide statistics — 5 004 — and charges every probe for about 5 004 × 2 descents. A `dim` group holds 10 rows, so it can hold at most 10 periods. The executor confirms it: **141 index searches for 141 probes**, one descent each.

`btcostestimate()` drops the skip model and costs a plain range scan only when the descents exceed the number of index pages. `reg2_3` has 18 160 pages, more than the roughly 10 000 descents, so the overestimate stays.

Rule 2 costs the same index scan a second time with the prefix quals only (`part`, `dim`) and caps the skip scan by that, plus one operator charge per suffix qual for every entry of the range. With `skipscan_guard.report = on` the planner prints both corrections for the probe path:

```
NOTICE:  skipscan_guard: index "reg2_3" skips column 3: X_pref=302595 ndistinct=5004 S=9.9 first-match=4.45 range-cap=4.55 startup 0.43 -> 4.45 total 3194.07 -> 4.55
```

`S = 9.9` is rule 1's estimate of `period` values per `dim` group (exponential backoff over the two ndistinct values); the real figure is up to 10. The total of the probe path drops from 3 194 to 4.55.

## Setup

```sql
drop table if exists reg2, tt2;
create table reg2 as
select 0 as part, d as dim,
       timestamp '2020-01-01' + ((d::bigint * 7919 + l * 104729) % 5000) * interval '6 hours' as period,
       (array[1,2,3,3,4,5,6,7,5,8])[1 + (d + l) % 10] as rtype,
       (d * 13 + l) % 100000 as rid, l as line, true as active, 1 as kind
from generate_series(1, 300000) d, generate_series(1, 10) l;
create index reg2_3 on reg2 (part, dim, period, rtype, rid, line);
create index reg2_2 on reg2 (part, rtype, rid, line);
create table tt2 as select (g * 2087) % 300000 + 1 as dim from generate_series(1, 141) g;
vacuum analyze reg2, tt2;
```

Query:

```sql
SELECT count(*), sum(line)
FROM reg2
WHERE part = 0 AND (rtype = 3 OR rtype = 5)
  AND EXISTS (SELECT 1 FROM tt2 WHERE tt2.dim = reg2.dim);
```

Settings per run:

```sql
LOAD 'pg_skipscan_guard';
SET max_parallel_workers_per_gather = 0;
SET skipscan_guard.enabled = off;                                  -- 1. stock
-- 2. stock, forced nested loop:
--    SET enable_hashjoin = off; SET enable_mergejoin = off;
--    SET enable_bitmapscan = off; SET enable_seqscan = off;
SET skipscan_guard.enabled = on; SET skipscan_guard.range_cap = off;  -- 3. rule 1 only
SET skipscan_guard.range_cap = on;                                   -- 4. rules 1 and 2
```

## Plans

### 1. Stock PostgreSQL 18

```
                                                                   QUERY PLAN                                                                   
------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=70385.57..70385.58 rows=1 width=16) (actual time=319.471..319.474 rows=1.00 loops=1)
   Buffers: shared hit=27844
   ->  Hash Semi Join  (cost=21663.55..70383.07 rows=500 width=4) (actual time=61.867..319.308 rows=564.00 loops=1)
         Hash Cond: (reg2.dim = tt2.dim)
         Buffers: shared hit=27844
         ->  Bitmap Heap Scan on reg2  (cost=21659.38..67553.88 rows=1074080 width=8) (actual time=60.995..201.535 rows=1200000.00 loops=1)
               Recheck Cond: ((part = 0) AND ((rtype = 3) OR (rtype = 5)))
               Heap Blocks: exact=25000
               Buffers: shared hit=27843
               ->  Bitmap Index Scan on reg2_2  (cost=0.00..21390.86 rows=1192600 width=0) (actual time=57.079..57.080 rows=1200000.00 loops=1)
                     Index Cond: ((part = 0) AND (rtype = ANY ('{3,5}'::integer[])))
                     Index Searches: 2
                     Buffers: shared hit=2843
         ->  Hash  (cost=2.41..2.41 rows=141 width=4) (actual time=0.086..0.088 rows=141.00 loops=1)
               Buckets: 1024  Batches: 1  Memory Usage: 13kB
               Buffers: shared hit=1
               ->  Seq Scan on tt2  (cost=0.00..2.41 rows=141 width=4) (actual time=0.008..0.017 rows=141.00 loops=1)
                     Buffers: shared hit=1
 Planning Time: 0.377 ms
 Execution Time: 319.679 ms
(20 rows)
```

### 2. Stock, nested loop forced

The plan the planner should have chosen, with the cost stock PostgreSQL 18 gives it: 3 194 per probe, 2.7 ms in reality.

```
                                                              QUERY PLAN                                                              
--------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=450386.15..450386.16 rows=1 width=16) (actual time=2.286..2.288 rows=1.00 loops=1)
   Buffers: shared hit=438
   ->  Nested Loop  (cost=3.19..450383.65 rows=500 width=4) (actual time=0.161..2.231 rows=564.00 loops=1)
         Buffers: shared hit=438
         ->  HashAggregate  (cost=2.76..4.17 rows=141 width=4) (actual time=0.076..0.102 rows=141.00 loops=1)
               Group Key: tt2.dim
               Batches: 1  Memory Usage: 32kB
               Buffers: shared hit=1
               ->  Seq Scan on tt2  (cost=0.00..2.41 rows=141 width=4) (actual time=0.010..0.029 rows=141.00 loops=1)
                     Disabled: true
                     Buffers: shared hit=1
         ->  Index Only Scan using reg2_3 on reg2  (cost=0.43..3194.14 rows=4 width=8) (actual time=0.013..0.014 rows=4.00 loops=141)
               Index Cond: ((part = 0) AND (dim = tt2.dim) AND (rtype = ANY ('{3,5}'::integer[])))
               Heap Fetches: 0
               Index Searches: 141
               Buffers: shared hit=437
 Planning:
   Buffers: shared hit=214
 Planning Time: 0.885 ms
 Execution Time: 2.706 ms
(20 rows)
```

### 3. Rule 1 only

Rule 1 raises startup costs only, so the total of the probe path stays at 3 194 and the plan does not change.

```
                                                                   QUERY PLAN                                                                   
------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=70385.57..70385.58 rows=1 width=16) (actual time=297.834..297.838 rows=1.00 loops=1)
   Buffers: shared hit=27844
   ->  Hash Semi Join  (cost=21663.55..70383.07 rows=500 width=4) (actual time=54.613..297.685 rows=564.00 loops=1)
         Hash Cond: (reg2.dim = tt2.dim)
         Buffers: shared hit=27844
         ->  Bitmap Heap Scan on reg2  (cost=21659.38..67553.88 rows=1074080 width=8) (actual time=53.990..186.533 rows=1200000.00 loops=1)
               Recheck Cond: ((part = 0) AND ((rtype = 3) OR (rtype = 5)))
               Heap Blocks: exact=25000
               Buffers: shared hit=27843
               ->  Bitmap Index Scan on reg2_2  (cost=0.00..21390.86 rows=1192600 width=0) (actual time=50.254..50.255 rows=1200000.00 loops=1)
                     Index Cond: ((part = 0) AND (rtype = ANY ('{3,5}'::integer[])))
                     Index Searches: 2
                     Buffers: shared hit=2843
         ->  Hash  (cost=2.41..2.41 rows=141 width=4) (actual time=0.077..0.079 rows=141.00 loops=1)
               Buckets: 1024  Batches: 1  Memory Usage: 13kB
               Buffers: shared hit=1
               ->  Seq Scan on tt2  (cost=0.00..2.41 rows=141 width=4) (actual time=0.007..0.015 rows=141.00 loops=1)
                     Buffers: shared hit=1
 Planning Time: 0.297 ms
 Execution Time: 298.026 ms
(20 rows)
```

### 4. Rules 1 and 2

```
                                                            QUERY PLAN                                                             
-----------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=664.21..664.22 rows=1 width=16) (actual time=1.591..1.592 rows=1.00 loops=1)
   Buffers: shared hit=432
   ->  Nested Loop  (cost=7.22..661.71 rows=500 width=4) (actual time=0.110..1.548 rows=564.00 loops=1)
         Buffers: shared hit=432
         ->  HashAggregate  (cost=2.76..4.17 rows=141 width=4) (actual time=0.075..0.096 rows=141.00 loops=1)
               Group Key: tt2.dim
               Batches: 1  Memory Usage: 32kB
               Buffers: shared hit=1
               ->  Seq Scan on tt2  (cost=0.00..2.41 rows=141 width=4) (actual time=0.008..0.027 rows=141.00 loops=1)
                     Buffers: shared hit=1
         ->  Index Only Scan using reg2_3 on reg2  (cost=4.45..4.62 rows=4 width=8) (actual time=0.009..0.010 rows=4.00 loops=141)
               Index Cond: ((part = 0) AND (dim = tt2.dim) AND (rtype = ANY ('{3,5}'::integer[])))
               Heap Fetches: 0
               Index Searches: 141
               Buffers: shared hit=431
 Planning Time: 0.306 ms
 Execution Time: 1.653 ms
(17 rows)
```
