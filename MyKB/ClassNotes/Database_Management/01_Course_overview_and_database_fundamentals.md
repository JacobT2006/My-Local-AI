# Course overview and database fundamentals

The course focuses on **designing, implementing, and using relational database management systems (RDBMSs)**, plus their internal storage and query-processing techniques.

- **Database:** organized, persistent collection of related data.
- **DBMS:** software that stores, retrieves, updates, protects, and coordinates access to data.
- **RDBMS:** DBMS based on tables (relations), keys, constraints, and relational operations.
- **Benefits:** data independence, concurrency, recovery, security, centralized administration, reduced application duplication, and efficient querying.
- **Schema:** relatively stable structure of a database; **instance:** its contents at a particular time.
- **DBA:** database administrator who manages access, storage, maintenance, and tuning.

### Typical database development workflow
1. Select application domain and gather requirements/business rules.
2. Create conceptual **ER model**.
3. Translate into relational tables and keys.
4. Normalize relations to reduce anomalies.
5. Choose DBMS and implement tables, constraints, and indexes.
6. Write queries and database-side logic.
7. Build the application interface and test it.

### Course logistics recorded in introductory slides
- Meetings: Monday and Wednesday, 9:30–10:45 a.m., MG 127.
- Instructor: Dr. Hien Nguyen; email `nguyenh@uww.edu`; office hours listed as Tuesdays 3–5 p.m., MG 106.
- Tentative grading: labs/homework **15%**, midterm **25%**, project **30%**, final **30%**.
- Introductory slide lists final exam **December 16, 2026, 7:45–9:45 a.m.** Verify current details in Canvas or the syllabus.
- Course project: build a database application with staged checkpoints, final presentation, report, code, and database.
- Primary text: *Database Management Systems*, Ramakrishnan and Gehrke, 3rd ed.

---

Back to [[MyKB/ClassNotes/Database_Management_Index|Database Management Systems index]].
