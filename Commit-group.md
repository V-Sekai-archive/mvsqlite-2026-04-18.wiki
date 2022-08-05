Commit group is a mechanism to atomically commit or rollback multiple transactions spanning different databases. (these databases need to have separate connections; `ATTACH` does not work *yet*)

## Usage

First, start a transaction and run queries on both connections, just as normally you would do.

```sql
BEGIN IMMEDIATE TRANSACTION;
-- SELECT ... / INSERT ... / UPDATE ... / DELETE ...
```

Ensure that there is actually an active transaction on each involved database (that is, an unused deferred transaction will not work).

At commit time, here's the magic: (these statements **must be executed on the same thread**!)

```sql
SELECT mv_commitgroup_begin(); -- on **either** transaction
COMMIT; -- on **all** transactions
SELECT mv_commitgroup_commit(); -- on **the same transaction** as the first statement.
```

`mv_commitgroup_commit` will return one of the three types of values:

- `NULL`: When there is nothing to commit.
- `conflict` (as a string): When a conflict occurred and no changes are committed.
- A 20-character hex string: The commit version, when commit succeeded.
