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

# workloadd, 64 threads
INSERT - Takes(s): 89.9, Count: 1755, OPS: 19.5, Avg(us): 2939115, Min(us): 17120, Max(us): 18006015, 99th(us): 12869631, 99.9th(us): 16842751, 99.99th(us): 18006015
READ   - Takes(s): 90.0, Count: 35946, OPS: 399.4, Avg(us): 10823, Min(us): 1160, Max(us): 78271, 99th(us): 52479, 99.9th(us): 72255, 99.99th(us): 77119

# workloade, 64 threads
INSERT - Takes(s): 300.0, Count: 8310, OPS: 27.7, Avg(us): 2075352, Min(us): 1610, Max(us): 21872639, 99th(us): 12525567, 99.9th(us): 17580031, 99.99th(us): 21315583
SCAN   - Takes(s): 300.0, Count: 160687, OPS: 535.6, Avg(us): 11161, Min(us): 1561, Max(us): 67775, 99th(us): 44415, 99.9th(us): 59231, 99.99th(us): 66239

# workloadf, 64 threads
READ   - Takes(s): 120.0, Count: 12459, OPS: 103.8, Avg(us): 30070, Min(us): 2262, Max(us): 139519, 99th(us): 93503, 99.9th(us): 133759, 99.99th(us): 139007
READ_MODIFY_WRITE - Takes(s): 120.0, Count: 6225, OPS: 51.9, Avg(us): 910238, Min(us): 14720, Max(us): 71172095, 99th(us): 17842175, 99.9th(us): 59899903, 99.99th(us): 63438847
UPDATE - Takes(s): 120.0, Count: 6227, OPS: 51.9, Avg(us): 902699, Min(us): 9248, Max(us): 72286207, 99th(us): 18104319, 99.9th(us): 61079551, 99.99th(us): 71630847
```