[dqlite](https://github.com/canonical/dqlite) and [rqlite](https://github.com/rqlite/rqlite) are two other "multi-machine" databases built on SQLite. Some of the key differences between mvsqlite and those two systems:

- **(*)**: mvsqlite is a **distributed** database, while dqlite and rqlite are **replicated** databases.
  - A *replicated* database replicates a full copy of your data to each machine in the cluster.
  - A *distributed* database shards and replicates your data, ensuring the existence of at least N copies without storing one full copy on each machine.
- **(+)**: mvsqlite is a drop-in replacement. To run existing applications with mvsqlite, setting `LD_PRELOAD` is enough.
- **(+)**: mvsqlite is more scalable than the alternatives. dqlite/rqlite use a single consensus group and scales to a few machines, while mvsqlite is based on FoundationDB which [is linearly scalable to hundreds of cores](https://apple.github.io/foundationdb/performance.html).
- **(+)**: mvsqlite has advanced multi-version features like point-in-time snapshot reads.
- **(+)**: Writes to mvsqlite [can be horizontally scaled](https://github.com/losfair/mvsqlite/wiki/Concurrency-and-conflict-check).
- **(-)**: Reads in mvsqlite are sensitive to network latency. The client is stateless, and data needs to be fetched from FDB on demand. This is partially mitigated by caching, prefetching, and differential cache invalidation.
- **(-)**: mvsqlite is a little more complex to deploy than the alternative.
  - Three moving parts: FoundationDB, `mvstore`, and `libmvsqlite_preload.so`, instead of a single library.
- **(-)**: mvsqlite is new. Really new. And has not received as much testing as the alternatives.
  - But you can rely on FDB's continuous backup to ensure your data integrity in case an unknown bug in mvsqlite corrupted your database.
