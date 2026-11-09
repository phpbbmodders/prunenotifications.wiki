# Optimizing the notifications table

Deleting rows does not always make the database smaller on disk. The space the rows used stays inside the table until the database reuses it or the table is rebuilt. **Optimize now** runs the command each database uses for that, and **Optimize after pruning** runs it automatically when a prune finishes.

On a large table an optimize can take from a few seconds to several minutes. Run it at a quiet time, and keep a database backup.

## What runs on each database

| Database | Command | What it does |
| --- | --- | --- |
| MySQL, MariaDB | `OPTIMIZE TABLE phpbb_notifications` | Rebuilds the table. When the table has its own file (`innodb_file_per_table`, on by default), the freed space goes back to the disk. |
| PostgreSQL | `VACUUM ANALYZE phpbb_notifications` | Marks the freed space as reusable and updates the table statistics. The file does not shrink. |
| SQLite | `VACUUM` | Rebuilds the whole database file, not only the notifications table, so the file shrinks. |
| MSSQL | `ALTER INDEX ALL ON phpbb_notifications REBUILD` | Rebuilds the table's indexes, which compacts the table inside the data file. The data file does not shrink. |

The table name follows your board's table prefix. Other databases show "Optimizing is not available for this database."

## How the board is affected while it runs

- **MySQL (InnoDB)**: the rebuild runs online, so the board keeps working; the table is locked only briefly at the start and end. The rebuild needs free disk space about the size of the table.
- **MariaDB**: the table is rebuilt the same way; whether it runs online depends on the MariaDB version, so check its documentation for `OPTIMIZE TABLE` if the board is busy.
- **PostgreSQL**: plain `VACUUM` does not block reading or writing.
- **SQLite**: the whole database is locked while `VACUUM` runs, and it needs free disk space up to twice the size of the database file.
- **MSSQL**: the extension runs a normal (offline) rebuild, so the table is locked while its indexes rebuild.

## Giving space back to the disk on PostgreSQL and MSSQL

The extension leaves these out on purpose, because they lock the table or the whole database for a long time. If you need the disk space back, run them yourself at a quiet time, with a backup:

- **PostgreSQL**: `VACUUM FULL phpbb_notifications;` rewrites the table into a new, smaller file. It locks the table for the whole run and needs free disk space about the size of the table.
- **MSSQL**: shrinking the data file (`DBCC SHRINKFILE`) gives space back, but it fragments indexes and the file usually grows again. Ask your database administrator or host first.

## Checking the table's size

Run one of these before and after pruning to see the difference. Change `phpbb_` if your table prefix is different.

MySQL and MariaDB, in megabytes:

```sql
SELECT ROUND((data_length + index_length) / 1024 / 1024, 1) AS size_mb
FROM information_schema.tables
WHERE table_schema = DATABASE() AND table_name = 'phpbb_notifications';
```

PostgreSQL:

```sql
SELECT pg_size_pretty(pg_total_relation_size('phpbb_notifications'));
```

MSSQL:

```sql
EXEC sp_spaceused 'phpbb_notifications';
```

SQLite keeps everything in one file, so compare the size of the database file itself.
