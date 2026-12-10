# Indexes: B+ trees and hashing

An **index** maps a search key to data entries or record identifiers (RIDs), accelerating access at a storage and update cost.

### B+ trees
- Balanced tree; all leaves are at the same depth.
- Internal nodes guide navigation; leaves hold sorted data entries and are linked for range scans.
- Lecture uses **order `d`**, but the occupancy statement must distinguish **leaf entries** from **internal-node separators and child pointers**. The exact minimum and maximum depend on how the course defines order and whether `d` counts keys, children, or data entries. For an internal node with `k` separator keys, there are normally `k + 1` child pointers. Record the instructor's exact rule for (a) minimum/maximum leaf entries, (b) minimum/maximum internal children (and corresponding separator keys), and (c) the root exception. Do not apply a leaf-entry rule to internal child pointers. The source notes do not specify enough detail to determine the course's precise `d` convention, so confirm it against the lecture diagram or worked example.
- **Equality search:** descend root to leaf, then retrieve matching data.
- **Range search:** descend to first matching leaf, then follow linked leaves.

**Worked search example:** Suppose the root separator is `30`, and its left leaf contains keys `10, 20` while its right leaf contains `30, 40, 50`. To find `40`, compare it with `30`, follow the right child pointer, and search that leaf. To find all keys from `20` through `40`, locate `20` in the first leaf and continue through the leaf links until passing `40`. This illustrates navigation and range scanning without assuming a particular split threshold.
- **Insert:** insert in leaf; on overflow split leaf and **copy up** separator; internal splits **push up** separator; root split raises height.
- **Delete:** remove; if underfull, borrow/redistribute from sibling or merge; changes may propagate upward and reduce height.
- Duplicate keys may use repeated entries, RID lists, or overflow pages.
- Large fanout makes B+ trees shallow, often a few page accesses per lookup.

### Hash indexes
- Apply hash function `h(k)` and map result to a bucket.
- **Static hashing:** fixed primary bucket count; overflow chains can grow as data expands.
- **Extendible hashing:** directory indexed by a prefix or suffix of hash bits, with **global depth** (number of directory bits) and **local depth** (number of hash bits distinguishing a bucket). Use the same bit convention consistently throughout an example.
- On bucket overflow: if local depth < global depth, split the bucket; if local depth equals global depth, double the directory and then split. Redistribute records using the next hash bit and update directory pointers.

**Worked directory example:** Let global depth be 2, so the directory has four entries: `00`, `01`, `10`, and `11`. Suppose entries `00` and `10` point to the same bucket with local depth 1, while `01` and `11` point to another bucket with local depth 1. If the first bucket overflows, its local depth (1) is less than the global depth (2), so split that bucket using one more hash bit; the directory does not need to double. If a bucket with local depth 2 overflows while global depth is 2, double the directory to global depth 3, then split and redistribute. Actual record placement depends on the records' hash-bit patterns and bucket capacity.
- Hash indexes are best for **equality** predicates; they do not naturally support ordered range scans.

### Clustered vs. unclustered
- **Clustered index:** data pages follow the search-key order, so matching ranges usually need relatively few data-page reads.
- **Unclustered index:** matching records may be scattered across pages, causing one random I/O per matching tuple in a pessimistic estimate.
- A table can have at most one physical clustering order at a time.
- **Primary index** in these lectures means the index search key contains the table primary key; **secondary** otherwise. Terminology can vary by system.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
