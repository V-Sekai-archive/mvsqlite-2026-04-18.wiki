Commit group is a mechanism to atomically commit or rollback multiple transactions spanning different databases. Databases in different connections "just work" under the default settings, but `ATTACH`-ed databases require some tweaks to work.

## Usage

First, start a transaction and run queries on both connections, just as normally you would do.

```sql
BEGIN;
-- SELECT ... / INSERT ... / UPDATE ... / DELETE ...
```

At commit time, here's the magic: (these statements **must be executed on the same thread**!)

```sql
SELECT mv_commitgroup_begin(); -- on **any transaction**, once
COMMIT; -- on **all** transactions; this doesn't actually commit, but just appends to the commit group

-- one of the following MUST be executed (paired with `mv_commitgroup_begin`)
SELECT mv_commitgroup_commit(); -- Commit. on **any transaction**, once
SELECT mv_commitgroup_drop(); -- Drop the changes (rollback). on **any transaction**, once
```

`mv_commitgroup_commit` will return one of the three types of values:

- `NULL`: When there is nothing to commit.
- `conflict` (as a string): When a conflict occurred and no changes are committed.
- A 20-character hex string: The commit version, when commit succeeded.

## Making commit group work with ATTACH-ed database

Currently it is not possible to `ATTACH` another database under the default settings, because SQLite in this case attempts to create a rollback journal on our VFS (which is not supported). However, this can be worked around by setting `pragma journal_mode = off` and doing transaction management **very carefully**:

```sql
-- All queries here must run on the same thread
PRAGMA journal_mode = off;

-- IMMEDIATE or EXCLUSIVE is needed
BEGIN IMMEDIATE;

-- Note the inversed order between `mv_commitgroup_begin` and user queries.
SELECT mv_commitgroup_begin();

-- Run your queries now, AFTER calling `mv_commitgroup_begin`
-- This is because an unexpected error may trigger rollback, which puts the database
-- into an undefined state if not used inside a commit group!
-- Something like...
INSERT INTO db2.t1 SELECT * from db1.t1;

COMMIT; -- this doesn't actually commit, but just appends to the commit group

-- depending on whether we got here successfully...
SELECT mv_commitgroup_commit(); -- or
SELECT mv_commitgroup_drop();

-- restore journal_mode to memory
PRAGMA journal_mode = memory;
```