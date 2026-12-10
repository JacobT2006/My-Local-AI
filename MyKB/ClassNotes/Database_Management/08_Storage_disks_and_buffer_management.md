# Storage, disks, and buffer management

### Storage hierarchy and disk access
- RAM is fast but volatile and costly; disk/SSD is persistent and larger; archival media is slower.
- Data moves between disk and RAM in **pages/blocks**.
- **HDD access time** is approximately **seek time + rotational latency + transfer time**. Seek time moves the head to the track; rotational latency waits for the sector; transfer time reads or writes the data.
- **SSD access** has no mechanical seek or rotational latency. Its access cost depends on controller, flash translation, queueing, page reads/programming, erase behavior, and interface overhead. The HDD formula should not be applied directly to an SSD.
- Sequential page placement, prefetching, and fewer random I/Os improve performance, although the size of the benefit differs between HDDs and SSDs.

**Disk example from lecture:** sector size 512 bytes; 50 sectors/track; 2,000 tracks/surface; five double-sided platters.
- Track capacity = `512 * 50 = 25,600 bytes = 25 KiB`.
- Surface capacity = `25 KiB * 2,000 = 50,000 KiB`.
- Disk capacity = `50,000 KiB * 10 = 500,000 KiB` (about 488.3 MiB).
- Cylinders = `2,000`.
- Valid block size is generally an integer multiple of sector size: 2,048 bytes yes, 256 bytes no.
- At 5,400 rpm, one revolution = `60/5400 s ~= 11.11 ms`; average rotational wait for uniformly random sector position ~= 5.56 ms.
- One track per revolution gives about `25 KiB / 0.01111 s = 2,250 KiB/s` (lecture rounds differently).

### Buffer pool
The **buffer manager** keeps copies of disk pages in RAM. If requested page is absent, it loads it into a free frame or evicts another page. A **dirty page** has changed and must be written before its frame can be safely reused.

**Worked replacement example:** Assume a buffer holds three pages and the access sequence is `A, B, C, A, D`. Under LRU, the hit on `A` makes `B` the least recently used page; loading `D` therefore evicts `B`. Under FIFO, the hit on `A` does not change its arrival age, so loading `D` evicts `A`, the page loaded first. This illustrates that LRU tracks recent use while FIFO tracks load order. MRU would evict the most recently used page; it can be useful for certain repeated sequential scans, but it is not universally better. A page that is pinned cannot be selected for eviction.

- **LRU:** evict least recently used page.
- **MRU:** evict most recently used page; sometimes advantageous for repeated scans.
- **FIFO:** evict oldest-loaded page.
- **Clock:** approximation to LRU using reference bits.
- **Pinned page:** cannot be evicted while in active use.
- **Sequential flooding:** repeated scans larger than the buffer can make LRU miss nearly every time.
- **Forced output:** explicitly flush pages to persistent storage for recovery/consistency requirements.

**Sequential-scan note:** If a scan touches more distinct pages than the buffer can hold and then repeats, LRU may evict pages before the next scan reuses them (sequential flooding). MRU can sometimes do better for a repeated cyclic scan because the page just used is less likely to be needed again immediately; the older pages may be revisited sooner. The best policy depends on the access pattern, not simply on the algorithm name.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
