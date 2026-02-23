# Database Relationships

## 1️⃣ One-to-One (1:1)

### Definition

A One-to-One relationship means that one record in a table is related to
only one record in another table, and vice versa.

### Explanation

-   Each row in Table A matches exactly one row in Table B.
-   Each row in Table B matches exactly one row in Table A.
-   A FOREIGN KEY is used to connect the tables.
-   A UNIQUE constraint is usually added to prevent multiple matches.

### Example

Each user has one profile.\
Each profile belongs to one user.

------------------------------------------------------------------------

## 2️⃣ One-to-Many (1:M)

### Definition

A One-to-Many relationship means that one record in Table A can be
related to many records in Table B.

### Explanation

-   One row in Table A can be linked to multiple rows in Table B.
-   Each row in Table B belongs to only one row in Table A.
-   The FOREIGN KEY is placed in the "many" table.

### Example

One user can create many posts.\
Each post belongs to only one user.

This is the most common relationship type in relational databases.

------------------------------------------------------------------------

## 3️⃣ Many-to-Many (M:N)

### Definition

A Many-to-Many relationship means that multiple records in Table A can
be related to multiple records in Table B.

### Explanation

-   A row in Table A can connect to many rows in Table B.
-   A row in Table B can also connect to many rows in Table A.
-   A third table (called a junction table or bridge table) is required.
-   The junction table contains two FOREIGN KEY columns.
-   The combination of these keys is usually the PRIMARY KEY.

### Example

Students can enroll in many courses.\
Courses can have many students.

------------------------------------------------------------------------

# Summary

-   One-to-One → One record matches one record.\
-   One-to-Many → One record matches many records.\
-   Many-to-Many → Many records match many records using a junction
    table.
