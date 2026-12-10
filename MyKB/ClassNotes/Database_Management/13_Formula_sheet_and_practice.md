# Formula sheet and practice

### Essential formulas
```text
Attribute closure X+        = repeatedly add RHS of FDs whose LHS is already in closure
BCNF                      = every nontrivial FD determinant is a superkey
3NF                       = every nontrivial X -> A has X superkey or A prime
Track capacity            = sectors/track * bytes/sector
Disk capacity             = surfaces * tracks/surface * sectors/track * bytes/sector
HDD access time           = seek + rotational latency + transfer
SSD access                = controller/flash/interface latency; no mechanical seek or rotation
One HDD rotation (seconds)= 60 / RPM
Average HDD rotation wait = 30 / RPM (uniform random position)
Tuple nested loop I/O     = B(R) + T(R) * B(S)
Block nested loop I/O     = B(R) + ceil(B(R)/(M-2)) * B(S)
External merge runs       = ceil(N/B)
External merge passes     = 1 + ceil(log_(B-1)(ceil(N/B))) [B >= 3, N > B; 1 if N <= B]
External merge I/O        ~= 2N * passes
```

### How to approach common questions
1. **Find candidate keys:** compute closures, identify superkeys, remove redundant attributes; check for all minimal keys.
2. **Highest normal form:** first check 2NF (partial dependency of non-prime attributes), then 3NF, then BCNF.
3. **BCNF decomposition:** identify violating FD; decompose; verify each component, losslessness, and dependency preservation separately.
4. **ER to relational:** write table for each entity, foreign keys for relationships, and special handling for weak entities/ISA.
5. **B+ tree insertion/deletion:** track occupancy, leaf split/copy-up vs internal push-up, borrowing and merging.
6. **Extendible hashing:** calculate hash bits, identify directory entry, check local/global depth, split/double only when needed.
7. **External sort:** calculate initial runs, fan-in, merge passes, then I/Os.
8. **Index selection:** identify equality/range, composite-key prefix, selectivity, clustered/unclustered data retrieval.
9. **Join cost:** write relation sizes in pages/tuples, available buffers, outer/inner choice, and formula before calculating.

### Sample self-test questions
- Why does `B -> C` violate 2NF when `BD` is the only candidate key and `C` is non-prime?
- Why can BCNF lose dependency preservation while remaining lossless?
- Why does an unclustered B+ tree often perform worse than a full scan for a large range result?
- Why does an extendible-hash directory double only when a splitting bucket's local depth equals global depth?
- How many external merge passes are needed for 1,000 pages and 11 buffers?
- Why might MRU outperform LRU for repeated sequential scans larger than the buffer pool?

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
