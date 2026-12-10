# Functional dependencies and normalization

### Functional dependencies (FDs)
`X -> Y` means: in every valid instance, any two tuples agreeing on attributes **X** must also agree on **Y**. This is a semantic constraint, not merely a pattern in sample data.

- **Attribute closure** `X+`: all attributes functionally determined by `X` using the FDs.
- **Superkey test:** `X` is a superkey of `R` if `X+` contains all attributes of `R`.
- **Candidate key test:** `X` is a superkey and removing any attribute makes it cease to be one.

### Computing closure
Start `X+ = X`. Repeatedly apply each `A -> B` where `A` is contained in the current closure, adding `B`, until no more attributes can be added.

**Example:** `R(A,B,C,D)`, FDs `{A -> BC, C -> AD}`. Show the closure steps rather than jumping directly to the result:

- For `A`: start `A+ = {A}`. Apply `A -> BC` to get `{A,B,C}`. Since `C` is now present, apply `C -> AD` to get `{A,B,C,D}`. Thus `A+ = ABCD`, so `A` is a candidate key.
- For `C`: start `C+ = {C}`. Apply `C -> AD` to get `{A,C,D}`. Since `A` is now present, apply `A -> BC` to get `{A,B,C,D}`. Thus `C` is a candidate key.
- `B+ = {B}` and `D+ = {D}`; neither is a key.
- Both FD left sides (`A`, `C`) are superkeys, so **R is BCNF**.

A closure is complete when a full pass through the FDs adds no new attributes.

### Normal forms
| Form | Requirement / practical test |
|---|---|
| 1NF | Values are atomic under the chosen relational representation; no repeating groups. |
| 2NF | In 1NF and no **non-prime** attribute depends on a proper subset of a candidate key. |
| 3NF | For every nontrivial FD `X -> A`, either `X` is a superkey **or** `A` is prime. |
| BCNF | For every nontrivial FD `X -> Y`, `X` must be a superkey. |

**Example:** `R(A,B,C,D)`, FDs `{B -> C, D -> A}`. The candidate key is `BD`. `C` depends on `B` alone and `A` on `D` alone. Both are partial dependencies on a composite candidate key. Hence the highest form is **1NF**.

### BCNF checking and decomposition
1. Compute all candidate keys (or otherwise establish which determinants are superkeys).
2. Check every **nontrivial** FD. If any determinant is not a superkey, BCNF is violated.
3. For violating `X -> Y`, decompose into `R1 = X union Y` and `R2 = R - (Y - X)`; project dependencies onto each relation and repeat as needed.
4. Verify **lossless join**: joining decomposed tables should reconstruct exactly the original relation, without spurious rows. For a binary decomposition of `R` into `R1` and `R2`, a standard lossless-join test is that the common attributes `(R1 intersect R2)` functionally determine all attributes of at least one component under the projected dependencies. In other words, the common attributes must be a superkey of `R1` or of `R2`.
5. Verify **dependency preservation**: project the original dependencies onto each component. The decomposition is dependency preserving when the union of those projected dependencies implies every original FD, so constraints can be checked without joining the decomposed tables.

**Important trade-off:** Lossless join and dependency preservation are different tests. A decomposition can reconstruct the original relation exactly when joined, yet require a join to check some original dependency. BCNF decomposition can be lossless yet fail to preserve every FD. A dependency-preserving 3NF decomposition is sometimes preferable.

**Worked distinction:** If a decomposition is lossless, it prevents spurious tuples when the components are joined. That fact alone does not prove that each original FD can be checked inside one component. Test losslessness using the common-attribute criterion (or chase, when needed); test dependency preservation by checking whether the projected dependencies imply the original dependencies.

**Example:** `R(A,B,C,D)` with `{A -> B, A -> C, BC -> D}`. `A+ = ABCD`, so `A` is a key; `BC` is not a superkey, so `BC -> D` violates BCNF. One lossless decomposition is `R1(B,C,D)` and `R2(A,B,C)` (intersection `BC`, which determines `D` in `R1`). But the original dependency `A -> B,C` remains in `R2` and `BC -> D` remains in `R1`, so this decomposition is also dependency preserving.

**Bad decomposition example:** `R(A,B,C,D)` with `{B -> C, D -> A}` split into `BC` and `AD`. The tables have no shared attributes, so their natural join is a Cartesian product; generally **not lossless**.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
