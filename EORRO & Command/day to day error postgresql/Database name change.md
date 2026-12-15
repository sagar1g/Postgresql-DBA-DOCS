# PostgreSQL Database Rename Failure: Incident Note

- **Database:** `rta_backend_test`
- **Status:** Resolved
- **Impact:** Unable to rename the database because other sessions were connected

---

## Error

```text
ERROR:  database "rta_backend_test" is being accessed by other users
DETAIL: There are 2 other sessions using the database.
SQL state: 55006
```

## Root cause

- **PostgreSQL cannot rename a database while any session is connected to it.**
- **2 other sessions** were still connected, probably the pgAdmin connection and an application session.
- The rename must be run from a different database, such as `postgres`.

## Solution

**1. See who is connected**

```sql
SELECT pid, usename, application_name, client_addr, state, backend_start
FROM pg_stat_activity
WHERE datname = 'rta_backend_test';
```

**2. Block new connections (optional but safer)**

```sql
ALTER DATABASE rta_backend_test WITH ALLOW_CONNECTIONS false;
```

If the application keeps reconnecting between steps, this stops it. **Turn it back on after the rename (step 5).**

**3. Terminate the remaining sessions**

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'rta_backend_test'
  AND pid <> pg_backend_pid();
```

**4. Rename immediately**

```sql
ALTER DATABASE rta_backend_test RENAME TO "rta_backend_Test";
```

The double quotes keep the capital `T`. Without quotes, PostgreSQL converts the name to lowercase.

**5. Re-enable connections**

```sql
ALTER DATABASE "rta_backend_Test" WITH ALLOW_CONNECTIONS true;
```

## Verification

```sql
SELECT datname, datallowconn FROM pg_database ORDER BY 1;
```

**Expected:** `rta_backend_Test` is listed and `datallowconn` is `t`.

## Notes

- **Run all steps from the `postgres` database**, not from `rta_backend_test`.
- **Disconnect pgAdmin** from the database first (right-click the database, then **Disconnect Database**).
- **Stop the application** that uses the database before terminating sessions, otherwise it reconnects.
- **Update connection strings** in applications and scripts to the new name.
- **A name with a capital letter must always be quoted**, for example `\c "rta_backend_Test"`.
- On RDS, sessions owned by `rdsadmin` cannot be terminated. They are short-lived, so retry after a few seconds.
