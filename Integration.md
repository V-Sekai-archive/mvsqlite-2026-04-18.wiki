## Preload mode

This is the "classical" mode and has the highest performance. But it requires the application to dynamically link SQLite.

Get the preload library from [Releases](https://github.com/losfair/mvsqlite/releases).

```bash
# Follow the steps to create the database first: https://github.com/losfair/mvsqlite#try-it
export RUST_LOG=info MVSQLITE_DATA_PLANE="http://localhost:7000"
LD_PRELOAD=./libmvsqlite_preload.so my_sqlite_app
```

## Patched `libsqlite3.so`

A patched `libsqlite3.so` that embeds mvSQLite is also provided. Feature and performance are equivalent to the preload mode. Get the file from [Releases](https://github.com/losfair/mvsqlite/releases).

```bash
export RUST_LOG=info MVSQLITE_DATA_PLANE="http://localhost:7000"
LD_LIBRARY_PATH=/path/to/libsqlite3 my_sqlite_app
```