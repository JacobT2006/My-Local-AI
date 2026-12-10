# External sorting

**Internal sorting** assumes data fits in memory. **External merge sort** handles data larger than RAM and minimizes disk I/O.

Let `N` = number of file pages and `B` = available buffer pages.

### Two-way merge sort
- Pass 0: sort one-page runs (or larger runs if memory permits).
- Each merge pass combines pairs of runs; two input buffers plus one output buffer suffice.
- With one-page initial runs, the initial run-generation pass creates `N` runs. The number of merge passes is `ceil(log2 N)`, so total passes are `1 + ceil(log2 N)` (counting run generation). I/O cost is approximately `2N * total_passes` when every pass reads and writes all pages. This is a simplified two-way model; a larger initial run size changes the number of initial runs.

### Multiway external merge sort
1. **Pass 0:** load up to `B` pages, sort them, write each sorted run. Number of initial runs `r = ceil(N/B)`.
2. **Merge:** use `B-1` input buffers and one output buffer, merging up to `B-1` runs per pass.
3. Number of passes = `1 + ceil(log_(B-1)(r))` for `B >= 3` (zero merge passes if `r = 1`).
4. Approximate I/O cost = `2N * number_of_passes`, assuming all intermediate and final results are written.

**Worked example:** `N=1,000`, `B=11`. Pass 0 can sort 11 pages at a time, so initial runs are `ceil(1000/11)=91`. The merge fan-in is `B-1=10`.

- After merge pass 1: combine groups of up to 10 runs, leaving `ceil(91/10)=10` runs.
- After merge pass 2: combine those 10 runs into one final run.
- Total passes, including pass 0: 3.
- Approximate I/O: `2 * 1,000 * 3 = 6,000` page I/Os, assuming every pass reads and writes all pages and no final-pass write is omitted.

If `N <= B`, the file fits in the available buffers for the initial in-memory sort: there is one sorted run and no merge pass. In that case total passes under this convention are 1, not a formula that counts an unnecessary merge.

- **Double buffering** overlaps CPU merge work with I/O.
- A **clustered B+ tree** can provide sorted data efficiently; an unclustered tree may cause excessive random I/O.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
