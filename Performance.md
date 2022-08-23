## Overview

There are a few performance characteristics of mvsqlite that might be surprising for SQLite users.

### Latency and throughput

Like all distributed databases, mvsqlite has a higher latency than a local database like the original SQLite - but it doesn't mean the throughput is lower too. Try to optimize your application according to SQLite's [Begin Concurrent](https://www.sqlite.org/cgi/src/doc/begin-concurrent/doc/begin_concurrent.md) performance advises to minimize conflicts and improve write throughput.

### Transaction creation and commits are slow

When a transaction is created, the current *read version* is fetched from `mvstore`. This is one RTT.

When a transaction is committed, the changed pages are submitted to `mvstore`. This is another RTT.

It is recommended to wrap as many operations as possible in a single transaction, as long as it stays within the size limit (300MB is a safe number).

## Optimizations

Recommended resources:

- [Caches and performance tuning](https://github.com/losfair/mvsqlite/wiki/Caches-and-performance-tuning)
- SQLite [Begin Concurrent](https://www.sqlite.org/cgi/src/doc/begin-concurrent/doc/begin_concurrent.md)
