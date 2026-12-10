# File and record organization

A **file** contains pages; pages contain records; records contain fields.

### File organizations
- **Heap (unordered) file:** insert into any available space; good for simple inserts, slower scans/search without an index.
- **Sorted/sequential file:** records ordered by search key; good for sequential and range access, more expensive updates.
- **Hash-organized file:** hash key determines target bucket/page; efficient equality access, poor range access.

### Page management
- Heap files may use a linked list of pages with free space or a **page directory** recording page locations and available space.
- **Fixed-length records:** straightforward offsets; deletion can compact, replace deleted slot with last record, or maintain free list.
- **Variable-length records:** offset/length descriptors and NULL bitmap support variable strings and optional values.
- **Slotted page:** header stores slot directory with record offsets and lengths. Records can move inside page without changing stable slot identifiers.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
