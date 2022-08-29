Performance numbers when running [go-ycsb](https://github.com/pingcap/go-ycsb). Tested with v0.1.16.

Note that ycsb is kind of like a "worst case" benchmark under mvSQLite's design:

- Each query runs in its own transaction by default and transaction init/commit in mvSQLite are not very cheap.
- Data access is uniformly distributed, while real-world applications usually have a few hot spots and a long tail. This basically makes our cache useless.

## Benchmark setup

- FoundationDB: 3 x i4i.large, instance store, double replication, ssd-2 storage engine, 2 processes per machine
- mvstore: 1 x c5.2xlarge, 3 processes
- go-ycsb: 1 x c6i.2xlarge

## Small table (2 million rows)

### go-ycsb parameters

```
"sqlite.db"="ycsb"
"threadcount"="64"
"sqlite.journalmode"="delete"
"sqlite.cache"="private"
"operationcount"="10000000"
"sqlite.maxopenconns"="1000"
"sqlite.maxidleconns"="1000"
"sqlite.optimistic"="true"
"recordcount"="2000000"
```

### Results

```
# workloada, 64 threads
READ   - Takes(s): 200.0, Count: 331277, OPS: 1656.5, Avg(us): 9720, Min(us): 1283, Max(us): 52639, 99th(us): 16847, 99.9th(us): 24591, 99.99th(us): 48927
UPDATE - Takes(s): 200.0, Count: 331796, OPS: 1659.2, Avg(us): 28831, Min(us): 13136, Max(us): 74559, 99th(us): 46719, 99.9th(us): 63839, 99.99th(us): 73151

# workloadb, 64 threads
READ   - Takes(s): 200.0, Count: 1474305, OPS: 7372.4, Avg(us): 7579, Min(us): 1222, Max(us): 47455, 99th(us): 13103, 99.9th(us): 17167, 99.99th(us): 35839
UPDATE - Takes(s): 199.9, Count: 77826, OPS: 389.2, Avg(us): 20619, Min(us): 11760, Max(us): 61599, 99th(us): 30463, 99.9th(us): 38367, 99.99th(us): 60031

# workloadc, 64 threads
READ   - Takes(s): 200.0, Count: 1894913, OPS: 9475.1, Avg(us): 6739, Min(us): 1006, Max(us): 49087, 99th(us): 12327, 99.9th(us): 16911, 99.99th(us): 48063

# workloadd, 64 threads
INSERT - Takes(s): 199.9, Count: 5444, OPS: 27.2, Avg(us): 2147441, Min(us): 12224, Max(us): 18497535, 99th(us): 9789439, 99.9th(us): 14000127, 99.99th(us): 16171007
READ   - Takes(s): 200.0, Count: 106614, OPS: 533.1, Avg(us): 8930, Min(us): 799, Max(us): 75903, 99th(us): 47519, 99.9th(us): 58271, 99.99th(us): 67071

# workloade, 64 threads
INSERT - Takes(s): 199.9, Count: 15628, OPS: 78.2, Avg(us): 642669, Min(us): 915, Max(us): 15876095, 99th(us): 7426047, 99.9th(us): 11911167, 99.99th(us): 13877247
SCAN   - Takes(s): 200.0, Count: 296066, OPS: 1480.4, Avg(us): 8819, Min(us): 855, Max(us): 61151, 99th(us): 31119, 99.9th(us): 52415, 99.99th(us): 58687

# workloadf, 64 threads
READ   - Takes(s): 200.0, Count: 603942, OPS: 3019.9, Avg(us): 9565, Min(us): 1587, Max(us): 51999, 99th(us): 16575, 99.9th(us): 22415, 99.99th(us): 49631
READ_MODIFY_WRITE - Takes(s): 200.0, Count: 302013, OPS: 1510.4, Avg(us): 32757, Min(us): 16376, Max(us): 73599, 99th(us): 52703, 99.9th(us): 66175, 99.99th(us): 72447
UPDATE - Takes(s): 200.0, Count: 302099, OPS: 1510.8, Avg(us): 23199, Min(us): 10224, Max(us): 65087, 99th(us): 39551, 99.9th(us): 53503, 99.99th(us): 63839
```
