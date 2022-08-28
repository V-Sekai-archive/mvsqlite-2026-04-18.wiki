Performance numbers when running [go-ycsb](https://github.com/pingcap/go-ycsb). Note that ycsb is kind of like a "worst case" benchmark under mvSQLite's design, as it runs each query in its own transaction by default and transactions in mvSQLite are not very cheap.

## Benchmark setup

- FoundationDB: 3 x i4i.large, double replication, ssd-2 storage engine, 2 processes per machine
- mvstore: 1 x c5.2xlarge, 2 processes
- go-ycsb: 1 x c6i.2xlarge

## go-ycsb parameters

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

## Results

```
# workloada, 64 threads NEW
READ   - Takes(s): 200.0, Count: 336211, OPS: 1681.1, Avg(us): 9040, Min(us): 2060, Max(us): 57087, 99th(us): 14327, 99.9th(us): 41215, 99.99th(us): 55391
UPDATE - Takes(s): 200.0, Count: 336718, OPS: 1683.7, Avg(us): 28884, Min(us): 14056, Max(us): 77503, 99th(us): 46719, 99.9th(us): 70399, 99.99th(us): 76543

# workloadb, 64 threads NEW
READ   - Takes(s): 200.0, Count: 1537361, OPS: 7687.2, Avg(us): 7289, Min(us): 1407, Max(us): 50463, 99th(us): 10967, 99.9th(us): 48159, 99.99th(us): 50143
UPDATE - Takes(s): 199.9, Count: 80634, OPS: 403.4, Avg(us): 19278, Min(us): 10808, Max(us): 64607, 99th(us): 27007, 99.9th(us): 60799, 99.99th(us): 63455

# workloadc, 64 threads NEW
READ   - Takes(s): 200.0, Count: 1973426, OPS: 9866.3, Avg(us): 6464, Min(us): 1294, Max(us): 49983, 99th(us): 9543, 99.9th(us): 47295, 99.99th(us): 49695

# workloadf, 64 threads NEW
READ   - Takes(s): 200.0, Count: 273979, OPS: 1369.9, Avg(us): 12229, Min(us): 2222, Max(us): 158335, 99th(us): 58943, 99.9th(us): 88319, 99.99th(us): 156415
READ_MODIFY_WRITE - Takes(s): 200.0, Count: 137102, OPS: 685.6, Avg(us): 43976, Min(us): 14320, Max(us): 204799, 99th(us): 151039, 99.9th(us): 190847, 99.99th(us): 202623
UPDATE - Takes(s): 200.0, Count: 137170, OPS: 685.9, Avg(us): 31773, Min(us): 7328, Max(us): 183423, 99th(us): 120575, 99.9th(us): 168063, 99.99th(us): 180735
```