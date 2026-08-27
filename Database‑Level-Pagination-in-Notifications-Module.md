Our Notifications API uses database‑level pagination, meaning the SQL query itself receives LIMIT and OFFSET values from Spring Data JPA. This ensures only the required slice of data is fetched from the database—fast, efficient, and scalable.

## Repository: Native SQL With Automatic Pagination

@Query(value = """
    SELECT n.notification_id,
           n.status,
           nt.type_name,
           n.message,
           n.created_at
    FROM notifications n
    JOIN notification_types nt ON n.type_id = nt.type_id
    WHERE n.user_id = :userId
    ORDER BY n.created_at DESC
    """,
    countQuery = """
        SELECT COUNT(*)
        FROM notifications n
        WHERE n.user_id = :userId
    """,
    nativeQuery = true)
Page<Object[]> findNotifications(String userId, Pageable pageable);

## Key Point

Spring Data JPA automatically appends:
LIMIT <pageSize> OFFSET <pageNumber * pageSize>

to this SQL before executing it.
We do not manually write LIMIT or OFFSET in the query.

## How Pagination Works
### 1. UI sends rowStart/rowEnd
rowStart = 20
rowEnd   = 29

### 2. Service converts to page + size
int limit = rowEnd - rowStart + 1;   // page size
int pageNumber = rowStart / limit;   // page index
Pageable pageable = PageRequest.of(pageNumber, limit);

### 3. JPA transforms the SQL
Final executed SQL becomes:
SELECT ...
FROM notifications n
WHERE n.user_id = ?
ORDER BY n.created_at DESC
LIMIT 10 OFFSET 20;

The database returns exactly the rows 20–29.

## Why Database‑Level Pagination?

* Fetches only required rows

* No in‑memory slicing

* High performance for large tables

* Clean separation between service logic and SQL execution

## End‑to‑End Flow

1. UI → rowStart/rowEnd

2. Service → converts to Pageable

3. Repository → native SQL + JPA pagination

4. Database → returns only the requested slice

5. Service → maps rows to DTOs and computes "new" vs "old"

