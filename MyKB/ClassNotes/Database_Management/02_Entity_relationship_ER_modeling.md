# Entity-relationship (ER) modeling

**ER modeling** captures application requirements before implementation.

| Concept | Meaning | Example |
|---|---|---|
| Entity | Distinguishable real-world object | A specific student |
| Entity set | Collection of similar entities | `Student` |
| Attribute | Property of entity/relationship | `studentID`, `name` |
| Domain | Allowed values | Integer, date, valid GPA range |
| Relationship | Association between entities | Student enrolls in Course |
| Key attribute | Identifies an entity uniquely | `studentID` |

### ER diagram notation used in lecture
- Rectangle = entity set; ellipse = attribute; underlined attribute = primary key.
- Diamond = relationship; lines connect participating entities.
- Arrows and line emphasis convey key/participation constraints; **follow the lecture's notation rather than assuming the textbook uses the same convention**.
- Relationship **cardinality**: 1:1, 1:N, N:1, or M:N.
- **Total participation**: every entity must participate (bold line in these lectures); **partial**: participation optional.
- **Binary** relationship: two entity sets; **ternary**: three. A ternary association may need a separate associative entity to preserve its semantics.
- **Role names** distinguish participation when an entity set relates to itself.

### Modeling choices
- Model a property as an **attribute** if it has no meaningful independent identity or relationships.
- Model it as an **entity** if it has its own attributes, lifecycle, or relationships.
- Avoid storing the same fact twice, such as a manufacturer address on every beer record.
- Choose domains based on actual business requirements, not assumptions.
- Be faithful to real rules, avoid redundancy, and keep the design simple.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
