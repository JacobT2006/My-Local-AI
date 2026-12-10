# Relational algebra and SQL

### Relational algebra
- **Selection** `sigma_condition(R)`: choose rows satisfying a predicate.
- **Projection** `pi_columns(R)`: choose attributes; mathematical projection removes duplicates.
- **Union** `R union S`: tuples in either compatible relation.
- **Difference** `R - S`: tuples in `R` but not `S`.
- **Cartesian product** `R x S`: all pairs of tuples.
- **Join** `R join_condition S`: matching tuples, often an equality on related keys.
- **Rename** `rho`: rename relation or attributes.
- **Extended relational algebra — grouping/aggregation:** groups tuples and computes counts, sums, averages, minima, or maxima. Grouping and aggregation extend the basic relational algebra operators.

### SQL query structure
```sql
SELECT department, COUNT(*) AS employees, AVG(salary) AS avg_salary
FROM Employee
WHERE active = TRUE
GROUP BY department
HAVING COUNT(*) >= 3
ORDER BY avg_salary DESC;
```
- `WHERE` filters individual input rows **before** grouping.
- `GROUP BY` forms groups; `HAVING` filters groups.
- `ORDER BY` determines output ordering.
- `DISTINCT` removes duplicate result rows.

**Logical SQL processing order (simplified):**

1. `FROM` and `JOIN` / `ON` identify and combine input rows.
2. `WHERE` filters rows.
3. `GROUP BY` forms groups.
4. `HAVING` filters groups.
5. `SELECT` computes the output expressions.
6. `DISTINCT` removes duplicate output rows, if requested.
7. `ORDER BY` sorts the result.
8. `LIMIT` / `OFFSET` restricts the returned rows where supported.

This is a logical model for understanding a query, not a requirement that the DBMS physically execute every operation in this exact sequence. SQL dialects differ in details.
- `INNER JOIN` returns matches; `LEFT JOIN` preserves unmatched rows from the left with NULLs on the right.
- `EXISTS` tests whether a correlated or uncorrelated subquery produces any row.
- `IN` tests membership; beware SQL's three-valued NULL logic, especially `NOT IN` with NULLs.
- `UNION` deduplicates; `UNION ALL` retains duplicates.

### Query example: join and aggregation
```sql
SELECT c.course_id, COUNT(e.student_id) AS enrollment_count
FROM Course AS c
LEFT JOIN Enrollment AS e ON e.course_id = c.course_id
GROUP BY c.course_id;
```
The left join retains courses with zero enrollments; counting `e.student_id` (not `*`) yields zero for those courses.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
