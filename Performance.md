Here are some performance numbers (at v0.1.16). Tested using [go-ycsb](https://github.com/pingcap/go-ycsb).

Note that ycsb's load pattern is suboptimal for mvSQLite: it uses only a single table, so there can be a lot of write-read conflicts.

## Benchmark setup

- FoundationDB: 3 x i4i.large, double replication, ssd-2 storage engine, 2 processes per machine
- mvstore: 1 x c5.2xlarge, 2 processes
- go-ycsb client: 1 x c6i.2xlarge

## go-ycsb config

```
"sqlite.db"="ycsb"
"threadcount"="64"
"sqlite.journalmode"="delete"
"sqlite.cache"="private"
"operationcount"="10000000"
"sqlite.maxopenconns"="1000"
"sqlite.maxidleconns"="1000"
"sqlite.optimistic"="true"
"recordcount"="4000000"
```

## Numbers

```
# workloada, 64 threads
READ   - Takes(s): 80.0, Count: 4267, OPS: 53.4, Avg(us): 30946, Min(us): 2560, Max(us): 140415, 99th(us): 92159, 99.9th(us): 123391, 99.99th(us): 140415
UPDATE - Takes(s): 80.0, Count: 4279, OPS: 53.5, Avg(us): 793533, Min(us): 11552, Max(us): 51642367, 99th(us): 13246463, 99.9th(us): 48988159, 99.99th(us): 51642367

# workloadb, 64 threads
READ   - Takes(s): 300.0, Count: 1074016, OPS: 3580.1, Avg(us): 6502, Min(us): 1223, Max(us): 53791, 99th(us): 10591, 99.9th(us): 51135, 99.99th(us): 53183
UPDATE - Takes(s): 300.0, Count: 56401, OPS: 188.0, Avg(us): 213272, Min(us): 11704, Max(us): 111607807, 99th(us): 2492415, 99.9th(us): 12574719, 99.99th(us): 48463871

# workloadc, 64 threads
READ   - Takes(s): 300.0, Count: 2611436, OPS: 8705.1, Avg(us): 7333, Min(us): 1655, Max(us): 51903, 99th(us): 10799, 99.9th(us): 50015, 99.99th(us): 51615
```