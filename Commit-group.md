Commit group is a mechanism to atomically commit or rollback multiple transactions spanning different databases. Databases in different connections "just work" under the different settings, while `ATTACH` requires `pragma journal_mode = off` (don't worry, it's safe as long as you don't execute the `ROLLBACK` statement).

## Usage

First, start a transaction and run queries on both connections, just as normally you would do.

```sql
BEGIN TRANSACTION;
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
