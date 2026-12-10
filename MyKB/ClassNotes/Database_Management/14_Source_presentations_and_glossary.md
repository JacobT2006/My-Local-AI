# Source presentations and glossary

### Source presentations
These notes are a consolidated study guide based on **11 uploaded lecture PowerPoints**. The source presentation filenames and individual slide references were not retained in the supplied Markdown source, so this section records the source set without inventing presentation titles. For exact slide wording, diagrams, and course-specific B+ tree conventions, consult the original lecture PowerPoints and current course materials.

### Glossary

| Term | Meaning |
|---|---|
| ACID | Atomicity, consistency, isolation, and durability; transaction properties. |
| Arity / degree | Number of attributes (columns) in a relation. |
| BCNF | Boyce-Codd Normal Form; every determinant of a nontrivial FD must be a superkey. |
| Buffer frame | RAM slot that can hold one database page. |
| Buffer pool | Collection of memory frames managed by the DBMS for cached pages. |
| Candidate key | Minimal set of attributes that uniquely identifies a tuple. |
| Cardinality | Number of tuples (rows) in a relation; in ER modeling, may also describe relationship multiplicity. |
| DBMS | Database management system. |
| Dirty page | Buffered page modified in memory and not yet written to persistent storage. |
| FD | Functional dependency, written `X -> Y`. |
| Foreign key | Attribute(s) referencing a key in another or the same relation. |
| HDD | Hard disk drive; magnetic storage with mechanical seek and rotational delay. |
| ISA | Subclass/superclass relationship in ER modeling. |
| JDBC | Java Database Connectivity API. |
| LRU / MRU | Least Recently Used / Most Recently Used buffer replacement policies. |
| M:N | Many-to-many relationship cardinality. |
| Page / block | Unit of data transfer between persistent storage and memory. |
| Prime attribute | Attribute belonging to at least one candidate key. |
| RID | Record identifier; identifies a record's physical or logical location. |
| SQL | Structured Query Language. |
| SSD | Solid-state drive; flash-based storage without mechanical seek or rotational latency. |
| Superkey | Attribute set that uniquely identifies tuples, possibly with redundant attributes. |
| Tuple | Row of a relation. |
| 1:N | One-to-many relationship cardinality. |
| 1:1 | One-to-one relationship cardinality. |

### Formula presentation notes

When using the formulas in these notes, define the variables and assumptions before substituting values:

- `B(R)`: number of pages occupied by relation/file `R`.
- `T(R)`: number of tuples in relation `R`.
- `M`: number of buffer pages available to an operator.
- `N`: number of pages to sort.
- `B`: number of buffer pages available to external merge sort (context distinguishes this from `B(R)`).
- `d`: B+ tree order parameter; use the exact occupancy convention specified in the course.

For I/O estimates, state whether the initial input read, final output write, intermediate writes, index traversal, and matching data-page retrieval are included. Simplified formulas are useful for comparing plans, but their assumptions must match the problem statement.

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
