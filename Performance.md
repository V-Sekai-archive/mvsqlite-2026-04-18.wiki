This page documents a few performance characteristics of mvsqlite that might be surprising for SQLite users.

## Latency is not throughput

Like all distributed databases, mvsqlite has a **much higher latency** than a local database like the original SQLite. If you run single-threaded benchmarks on mvsqlite you will almost always find mvsqlite to be **30x slower** than SQLite itself. But you will also see that CPU and I/O are far from saturation - actually, I'm seeing only about 15% CPU usage when running SQLite's `speedtest1` benchmark!

To test for mvsqlite's real throughput, you need to run the test concurrently with many threads like what people do when benchmarking MySQL or PostgreSQL. Unfortunately, there isn't many benchmarks that test SQLite concurrently - maybe time to port TPC-C?

As an unscientific test, I have tried running four instances of `speedtest1` on the same `mvstore` (backed by a single-machine FDB), and there isn't any single-thread speed reduction compared to running only one instance.

## Transaction creation and commits are slow

When a transaction is created, the current *read version* is fetched from `mvstore`. This is one RTT.

When a transaction is committed, the changed pages are submitted to `mvstore`. This is another RTT.

It is recommended to wrap as many operations as possible in a single transaction, as long as it stays within the size limit (300MB is a safe number).