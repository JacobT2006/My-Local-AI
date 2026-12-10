# Relational model and ER-to-table translation

| Mathematical term | Common table term |
|---|---|
| Relation | Table |
| Tuple | Row |
| Attribute | Column |
| Domain | Allowed type/value set |
| Degree / arity | Number of columns |
| Cardinality | Number of rows |
| Relation schema | Table definition |
| Relation instance | Actual rows at a time |

A relation is mathematically a **set of tuples** (duplicates excluded and row order irrelevant). SQL tables commonly use **bag semantics** unless `DISTINCT` is specified.

### ER translation rules
1. **Entity set:** create table with its attributes and primary key.
2. **M:N relationship:** create separate table containing keys of both participants (as foreign keys) plus relationship attributes; combined keys usually form its primary key.
3. **1:N relationship:** often place the `1` side's key as a foreign key in the `N` side; include relationship attributes there if appropriate.
4. **1:1 relationship:** choose a side to hold a unique foreign key; enforce participation/NULL rules as needed.
5. **Weak entity:** include owner key as foreign key and part of weak entity's composite primary key; identifying relationship often needs no separate table.
6. **ISA hierarchy:** choose one of the superclass/subclass strategies described above.

**ER-to-table example:** If each department can have many students and each student belongs to at most one department (a 1:N relationship), put `department_id` as a foreign key in `Student`, the N-side table. If students can enroll in many courses and courses can contain many students (M:N), create an `Enrollment` table with both foreign keys and any relationship attributes, such as `enrolled_on`. For a 1:1 relationship, place a `UNIQUE` foreign key on one side; use `NOT NULL` if that side must participate. The best side depends on participation and optionality rules.

Example:
```sql
CREATE TABLE Student (
    student_id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
CREATE TABLE Course (
    course_id VARCHAR(20) PRIMARY KEY,
    title VARCHAR(100) NOT NULL
);
CREATE TABLE Enrollment (
    student_id INTEGER REFERENCES Student(student_id),
    course_id VARCHAR(20) REFERENCES Course(course_id),
    enrolled_on DATE,
    PRIMARY KEY (student_id, course_id)
);
```

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
