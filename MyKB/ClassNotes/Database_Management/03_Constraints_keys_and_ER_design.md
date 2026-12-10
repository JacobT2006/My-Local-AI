# Constraints, keys, and ER design

### Constraints
A **constraint** is a rule that must always hold for valid data.

- **Key constraint:** no two entities share the same identifying key.
- **Domain constraint:** value belongs to permitted set, e.g. `0 <= GPA <= 4`.
- **Participation constraint:** optional or mandatory relationship participation.
- **Referential integrity:** referenced entity/row must exist.
- **Single-valued constraint:** at most one value or related entity in a role.
- **General constraint:** e.g. no more than 50 students in a class.

### Key terminology
- **Superkey:** any attribute set that uniquely identifies rows; may contain unnecessary attributes.
- **Candidate key:** minimal superkey, with no redundant attribute.
- **Primary key:** selected candidate key.
- **Alternate key:** candidate key not chosen as primary.
- **Composite key:** key of multiple attributes.
- **Foreign key:** field(s) referring to candidate/primary key in another table, enforcing referential integrity.
- **Prime attribute:** belongs to at least one candidate key; **non-prime:** belongs to none.

**Key example:** Suppose `Student(student_id, email, name)` has unique, non-NULL `student_id` and `email` values. Both `{student_id}` and `{email}` are candidate keys. If `student_id` is selected as the primary key, `email` is an alternate key. `{student_id, name}` is a superkey but not a candidate key because `name` is unnecessary. In `Enrollment(student_id, course_id, enrolled_on)`, the pair `{student_id, course_id}` is a composite primary key; each component can also be a foreign key to its parent table.

### Strong, weak, and subclass entities
- **Strong entity:** independently identifiable by its own key.
- **Weak entity:** requires an owner entity's key plus a partial key; it participates totally in the identifying relationship. Example: `(teamID, playerNumber)` when jersey numbers are unique only within teams.
- **Subclass / ISA:** subtype inherits superclass properties, e.g. `Product` -> `SoftwareProduct`.
- Subclass mapping alternatives: (1) separate full tables for concrete types, (2) superclass table plus subtype tables with shared key, (3) single wide table with nullable subtype columns. Trade-offs concern joins, redundancy, and NULLs.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
