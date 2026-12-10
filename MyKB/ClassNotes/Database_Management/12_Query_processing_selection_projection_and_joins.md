# Query processing, selection, projection, and joins

### Query pipeline
SQL is parsed, optimized into a plan, then executed using physical operators.
- **Logical operator:** *what* result is required (`select`, `project`, `join`).
- **Physical operator:** *how* to compute it (`file scan`, `index scan`, `hash join`, `sort-merge join`).
- Optimizer compares candidate access paths using estimated selectivity and I/O cost.

### Selection access paths
- **Full file scan:** read every page; cost approximately `B(R)` I/Os.
- **Hash index:** useful for equality on full indexed key.
- **B+ tree:** equality and range predicates; leftmost prefix of composite key matters.
- For conjunctions (`AND`), use a matching selective index and filter remaining conditions, or intersect RID lists.
- For disjunctions (`OR`), combining index results generally requires suitable access for every branch; otherwise scan may be better.
- **Selectivity** = fraction of rows matching predicate. Smaller selectivity can make index access attractive.

**Worked index example:** Suppose a table occupies 1,000 data pages. A predicate matches 5 rows. A suitable B+ tree can locate the matching key range with a small number of index-page reads, then fetch the matching records. If the index is clustered, nearby matching records may share data pages. If it is unclustered, the 5 records may require several scattered data-page reads. For a predicate matching most rows, those scattered reads can cost more than scanning all 1,000 pages. The optimizer compares estimated I/O costs; selectivity alone does not decide the access path. A hash index is generally suited to equality lookup, while a B+ tree also supports ordered ranges.

### Projection with DISTINCT
- Without deduplication: scan and emit requested columns.
- **Sort-based:** project columns, sort, discard adjacent duplicates.
- **Hash-based:** hash projected tuples, retain one copy; if memory insufficient, partition first then deduplicate partitions.
- Sorting is often preferred when ordered output is useful or hash skew is problematic.

### Join algorithms
Let `B(R)` = pages of R; `T(R)` = tuples of R; `M` = buffer pages.

| Join | Idea | Simplified cost / considerations |
|---|---|---|
| Simple tuple nested loop | For every tuple of R, inspect S | `B(R) + T(R)*B(S)` page I/Os when R is read once and S is rescanned for each tuple of R; very expensive. |
| Page nested loop | For every R page, scan S | `B(R) + B(R)*B(S)` I/Os. |
| Block nested loop | Keep `M-2` outer pages in memory, scan inner per block | `B(R) + ceil(B(R)/(M-2))*B(S)` I/Os. |
| Index nested loop | For each outer tuple, probe index on inner join key | `B(R) + T(R)*(index probe + matching data retrieval)` approximately. |
| Sort-merge | Sort both inputs on join key, then merge | `sort(R)+sort(S)+merge scan`, often good for large sorted inputs. |
| Hash join | Partition/build hash table on smaller input, probe with other | Efficient equijoins; performance depends on memory and skew. |

**Lecture example:** `Sailor` = 500 pages; `Reserve` = 1,000 pages; block nested loop with 100-page outer blocks: `500 + 5*1000 = 5,500 I/Os`. This is vastly cheaper than repeated tuple-by-tuple scans.

**Join algorithm comparison:**

- **Tuple nested loop:** simple and works for general join conditions, but can be very expensive because it repeatedly scans the inner relation.
- **Page nested loop:** reads the outer relation page by page and rescans the inner relation for each outer page. It reduces repeated work compared with tuple-at-a-time processing.
- **Block nested loop:** uses `M-2` pages for an outer block, one page for the inner scan, and one output page. It usually improves on page nested loop when more buffers are available.
- **Index nested loop:** useful when the inner join key has a suitable index and the outer input is not too large; random lookups can be expensive for many matches, especially with an unclustered index.
- **Sort-merge join:** sorts inputs on the join key and then scans them in order. It is attractive when inputs are already sorted or sorting cost can be shared; it supports equality joins and can support some ordered join conditions.
- **Hash join:** builds/probes hash structures for equality joins and is often efficient when the build side fits in memory or can be partitioned effectively. Skew and insufficient memory can increase cost.

**Join optimization tips:** put the smaller relation on the outer side for block nested loops, use indexes when inner probes are selective, and account for clustering and available buffers. Compare total costs, including any required sorting, partitioning, and data-page retrieval; no algorithm is best for every query.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
