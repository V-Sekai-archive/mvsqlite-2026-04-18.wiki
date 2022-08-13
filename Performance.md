## A quick look

The time it takes to run SQLite's own `speedtest1` benchmark on mvsqlite is about 2x compared to native.

## Details

There are a few performance characteristics of mvsqlite that might be surprising for SQLite users.

### Latency and throughput

Like all distributed databases, mvsqlite has a higher latency than a local database like the original SQLite - but it doesn't mean the throughput is lower too. Actually, mvsqlite can linearly scale reads out-of-the-box, and can also linearly scale writes if you partition your data. (partitioning does not break transactions! check out [commit groups](https://github.com/losfair/mvsqlite/wiki/Commit-group))

### Transaction creation and commits are slow

When a transaction is created, the current *read version* is fetched from `mvstore`. This is one RTT.

When a transaction is committed, the changed pages are submitted to `mvstore`. This is another RTT.

It is recommended to wrap as many operations as possible in a single transaction, as long as it stays within the size limit (300MB is a safe number).