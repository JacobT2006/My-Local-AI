# Database programming

The Week 10 deck introduces **stored procedures, cursors, dynamic SQL, indexes, and JDBC**.

- **Stored procedure:** reusable SQL/program logic executed within the database; useful for consistent operations and reducing client round trips.
- **Parameters:** input, output, or input/output depending on DBMS.
- **Cursor:** iterates over query results row by row. Prefer set-based SQL when possible for clarity and performance.
- **Dynamic SQL:** constructs SQL at runtime; use parameter binding rather than concatenating untrusted input to prevent injection. Parameters normally represent data values, not SQL identifiers or keywords. For a dynamic table name, column name, or sort direction, validate against a strict allowlist and quote identifiers using the DBMS's supported mechanism; do not treat user-supplied identifier text as a bound value.

**Example:** `SELECT name FROM Student WHERE student_id = ?` is suitable for a prepared statement because the changing input is a value. Bind the ID with the driver's parameter API. Do not build the query as `"... WHERE student_id = " + userInput`. A placeholder generally cannot stand for a table name, such as `FROM ?`; select identifiers from trusted application-defined choices instead.
- **Trigger:** logic executed automatically on specified table events such as INSERT, UPDATE, or DELETE. Avoid hidden side effects and recursive trigger chains.
- **JDBC:** Java API for database connectivity. Core flow: obtain `Connection`, create `PreparedStatement`, bind values, execute, process `ResultSet`, close resources.

```java
String sql = "SELECT name FROM Student WHERE student_id = ?";
try (PreparedStatement ps = conn.prepareStatement(sql)) {
    ps.setInt(1, 42);
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) System.out.println(rs.getString("name"));
    }
}
```

**Transactions:** group related operations into a unit; commit on success and roll back on failure. ACID describes four transaction properties:

- **Atomicity:** all operations in the transaction succeed as a unit, or the transaction is rolled back; partial completion is not exposed as a committed result.
- **Consistency:** a committed transaction takes the database from one valid state to another, preserving declared constraints and application rules.
- **Isolation:** concurrent transactions are controlled so their combined behavior meets the DBMS's isolation guarantees. The exact guarantees depend on the isolation level.
- **Durability:** once committed, changes survive subsequent failures according to the DBMS's recovery and storage guarantees.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
