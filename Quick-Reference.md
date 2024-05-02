# Data Plane & Admin API

## Environment Variables:

Set the following environment variables as per your requirements:

- **Global data plane (required):**
  ```bash
  export MVSQLITE_DATA_PLANE=http://localhost:7000
  ```
- **Global page size (optional, default is 8192):**
  ```bash
  export MVSQLITE_SECTOR_SIZE=16384
  ```
- **Page cache size per connection (optional, in number of pages):**
  ```bash
  export MVSQLITE_PAGE_CACHE_SIZE=1000
  ```

## Namespace Management:

You can manage namespaces using the following commands:

- **Create a namespace:**
  ```bash
  curl localhost:7001/api/create_namespace -d '{"key":"hello-world"}'
  ```
- **Create a namespace protected by hashproof:**
  ```bash
  curl localhost:7001/api/create_namespace -d '{"key":"hello-world:xxxxxxxxxxxx"}'
  ```
  *Note: Replace `xxxxxxxxxxxx` with `hex(blake3(secret))`.*

- **Delete a namespace:**
  ```bash
  curl localhost:7001/api/delete_namespace -d '{"key":"hello-world"}'
  ```
- **Rename a namespace:**
  ```bash
  curl localhost:7001/api/rename_namespace -d '{"old_key":"my-old-ns","new_key":"my-new-ns"}'
  ```
- **List all namespaces:**
  ```bash
  curl localhost:7001/api/list_namespace
  ```
- **List namespaces by prefix:**
  ```bash
  curl localhost:7001/api/list_namespace?prefix=alice/
  ```

*Note: "Namespace" is the storage layer's name for a SQLite database.*

## Connect to Database:

Use the following commands to connect to a database:

- **Connect to a database without authentication:**
  ```bash
  sqlite3 mydatabase
  ```
- **Connect to a database with hashproof authentication:**
  ```bash
  sqlite3 mydatabase:xxxxxxxxxxxx.yyyyyyyyyyyy
  ```
  *Note: Replace `xxxxxxxxxxxx` and `yyyyyyyyyyyy` with `hex(blake3(secret)) hex(secret)` respectively.*

- **Connect to a database with a custom page size:**
  ```bash
  sqlite3 "file:mydatabase?vfs=mvsqlite-16384"
  ```

## SQL Functions:

Use the following SQL functions as per your requirements:

- **Pin the database to a specific version:**
  ```sql
  SELECT mv_pin_version('main', '00000481e4aef869ffff');
  ```
- **Unpin database version:**
  ```sql
  SELECT mv_unpin_version('main');
  ```
- **Convert a past time to version:**
  ```sql
  SELECT mv_time2version('main', strftime('%s', '2022-10-02T04:33:04.809Z'));
  ```
- **Get the current version of this cluster:**
  ```sql
  SELECT mv_time2version('main', 0);
  ```
- **Get the last version of the database seen by the client:**
  ```sql
  SELECT mv_last_known_version('main');
  ```

## Quick Start Commands:

Use the following commands to quickly start your application:

- **Run the storage layer:**
  ```bash
  RUST_LOG=info mvstore --data-plane 127.0.0.1:7000 --admin-api 127.0.0.1:7001 --metadata-prefix mvstore --raw-data-prefix m
  ```
- **Run your application:**
  ```bash
  MVSQLITE_DATA_PLANE=http://localhost:7000 RUST_LOG=info LD_PRELOAD=./libmvsqlite_preload.so ./my-app
  ```

## Version Management:

Manage versions using the following commands:

- **Delete old versions in a namespace before a point in time:**
  ```bash
  curl localhost:7001/api/truncate_namespace -d '{"key":"hello-world", "before_version":"00000481e4aef869ffff", "apply":true}'
  ```
- **Run garbage collection on a namespace:**
  ```bash
  curl localhost:7001/api/delete_unreferenced_content -d '{"key":"hello-world", "apply":true}'
  ```