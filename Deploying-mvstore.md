**This page should not be considered complete; I'm starting to roll out mvsqlite on my personal projects and writing down my experience here.**

- Backup

mvsqlite is beta software. To ensure the safety of your data in case a bug in mvsqlite corrupted the database, it's suggested to enable [FoundationDB continuous backup](https://apple.github.io/foundationdb/backups.html) so that the cluster can be PITR'd back to the "last known good state".

- Security

See [the Security page](https://github.com/losfair/mvsqlite/wiki/Security).