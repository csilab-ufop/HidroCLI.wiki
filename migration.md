# Database migrations

HidroCLI uses [Alembic](https://alembic.sqlalchemy.org/) to manage schema
changes for the Hidro and Client SQLite databases. The migration command is
installed with HidroCLI as `hidro-orm`.

The migrations manage **schema only**. Reference data and observation data
continue to be populated by the normal HidroCLI sync jobs.

## Migration chains

There are two independent migration chains:

| Target   | Database        | Default path   |
|----------|-----------------|----------------|
| `hidro`  | Hidro database  | `db/hidro.db`  |
| `client` | Client database | `db/client.db` |

Each database has its own `alembic_version` table, so the two chains can be at
different revisions.

The initial revision is `v0.0.0`. It is a snapshot of the current ORM schema and
is independent of the HidroCLI package version.

## Command overview

```text
usage: hidro-orm [-h] [--hidro HIDRO] [--client CLIENT] [--verbose]
                 {hidro,client,all}
                 {upgrade,stamp,current,history,heads,check} ...

Manage Alembic schema revisions for the Hidro and Client databases.

positional arguments:
  {hidro,client,all}    Database chain to operate on: hidro, client, or all
  {upgrade,stamp,current,history,heads,check}
    upgrade             Apply migrations
    stamp               Adopt a legacy database
    current             Show the current revision
    history             Show the revision chain
    heads               Show the head revisions
    check               Compare ORM metadata with the database

options:
  -h, --help            show this help message and exit
  --hidro HIDRO         Hidro database path
  --client CLIENT       Client database path
  --verbose, -v         Show Alembic logging and full tracebacks

Examples:
  hidro-orm --hidro db/hidro.db hidro current
  hidro-orm --hidro db/hidro.db hidro stamp v0.0.0
  hidro-orm --hidro db/hidro.db --client db/client.db all upgrade
```

Targets:

- `hidro` — operate on the Hidro database only
- `client` — operate on the Client database only
- `all` — operate on both, Hidro first and then Client

Commands:

| Command              | Description                                                                                                                   |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `upgrade [REVISION]` | Apply migrations. Defaults to `head`. Creates the full schema when the database is missing or empty.                          |
| `stamp REVISION`     | Adopt an existing database by writing the revision without running table DDL. Used once for databases created before Alembic. |
| `current`            | Print the current revision, `unstamped`, or `missing`.                                                                        |
| `history`            | Print the revision chain.                                                                                                     |
| `heads`              | Print the head revision.                                                                                                      |
| `check`              | Compare the ORM metadata with the database. Exits with status `1` if they differ.                                             |

`downgrade` is not exposed by `hidro-orm`. Downgrading the baseline would drop
every table, so it is deliberately left out of the public interface.

Global options:

- `--hidro PATH` — Hidro database path; defaults to `db/hidro.db`
- `--client PATH` — Client database path; defaults to `db/client.db`
- `--verbose`, `-v` — show Alembic logging and full tracebacks

Options must come before `TARGET`:

```bash
hidro-orm --hidro db/hidro.db hidro current
```

## New databases

For a fresh installation, create both schemas with:

```bash
hidro-orm \
  --hidro db/hidro.db \
  --client db/client.db \
  all upgrade
```

This creates the user tables plus the `alembic_version` table in each database.

## Existing databases: one-time stamp

Databases created before Alembic have no `alembic_version` table. HidroCLI
does not stamp them automatically. Adopt each database explicitly:

```bash
hidro-orm --hidro db/hidro.db hidro stamp v0.0.0
hidro-orm --client db/client.db client stamp v0.0.0
```

Or both at once:

```bash
hidro-orm \
  --hidro db/hidro.db \
  --client db/client.db \
  all stamp v0.0.0
```

`stamp` performs a safety check before writing anything:

1. It compares the current schema with the ORM metadata.
2. If the schemas differ, it prints the differences and aborts.
3. If they match, it creates `alembic_version` and writes `v0.0.0`.

It does **not** scan table rows, so it is fast even on very large databases.
It also refuses to stamp an empty database; use `upgrade` for a new database.

If a database is already stamped at `v0.0.0`, stamping again is a no-op. If it is
stamped at a different revision, the command aborts and tells you to use
`upgrade`.

## Regular upgrades

After installing a newer HidroCLI version:

```bash
hidro-orm --hidro db/hidro.db --client db/client.db all current
hidro-orm --hidro db/hidro.db --client db/client.db all upgrade
hidro-orm --hidro db/hidro.db --client db/client.db all check
```

`all` runs Hidro first and then Client. A failing migration stops at the
database that raised it; `check` reports drift for each database and exits
with status `1` if any differ.

## Inspecting revisions

```bash
# Current revision of one database
hidro-orm --hidro db/hidro.db hidro current

# Both databases
hidro-orm --hidro db/hidro.db --client db/client.db all current

# Revision chain
hidro-orm --hidro db/hidro.db hidro history

# Head revision
hidro-orm --hidro db/hidro.db hidro heads
```

`current` reports:

- `v0.0.0` — database is stamped at the baseline
- `unstamped` — the database exists but has no `alembic_version` row
- `missing` — the database file does not exist

## Startup behavior

At startup, `hidrocli` brings each configured database to `head`:

- A missing or empty database is created from the `v0.0.0` baseline.
- A stamped database is upgraded to the latest revision.
- An existing database without `alembic_version` **fails closed**:

```text
Database 'db/hidro.db' is not Alembic-versioned.
Run once:
  hidro-orm --hidro db/hidro.db hidro stamp v0.0.0
```

There is no silent `create_all` fallback anymore.

## Detecting schema drift

`check` compares the managed ORM metadata with the database:

```bash
hidro-orm --hidro db/hidro.db hidro check
```

- Exit status `0`: no differences
- Exit status `1`: differences were printed

`check` requires a stamped database. Run `stamp` or `upgrade` first.

Tables that are outside the managed ORM metadata are ignored by the
comparison, so a database may contain extra unmanaged tables without failing
the check. Missing or changed managed tables and columns are still reported.

## Large databases

The Hidro database can be very large. Follow these rules when writing future
revisions:

- Prefer additive changes such as `ADD COLUMN` and index creation.
- Do not use `batch_alter_table` on large tables; SQLite implements it by
  rebuilding the table.
- Review generated migrations before applying them.
- Take a filesystem snapshot or backup before the first migration on a
  production database.
- Run `check` after upgrading.

The Alembic environment sets `render_as_batch=False` so autogenerate does not
silently produce table rebuilds.

## Raw Alembic usage

The `hidro-orm` command is the recommended interface. Maintainers can also use
Alembic directly:

```bash
.venv/bin/alembic \
  -c hidro_orm/migrations/hidro/alembic.ini \
  -x db_path=db/hidro.db \
  current
```

```bash
.venv/bin/alembic \
  -c hidro_orm/migrations/hidro/alembic.ini \
  -x db_path=db/hidro.db \
  upgrade head
```

```bash
.venv/bin/alembic \
  -c hidro_orm/migrations/hidro/alembic.ini \
  -x db_path=db/hidro.db \
  check
```

To create a new revision:

```bash
.venv/bin/alembic \
  -c hidro_orm/migrations/hidro/alembic.ini \
  -x db_path=db/hidro.db \
  revision --autogenerate -m "describe the change"
```

Use the equivalent `client` configuration for the Client database:

```text
hidro_orm/migrations/client/alembic.ini
```

After generating a revision, review the file in `versions/`, apply it to a
temporary database, and run `check` before committing it.

## Exit codes

| Code | Meaning                          |
|------|----------------------------------|
| `0`  | Success                          |
| `1`  | Migration or schema check failed |
| `2`  | Invalid command-line usage       |

## Troubleshooting

### `Database ... is not Alembic-versioned`

The database has tables but no `alembic_version` table. Run the one-time
`stamp v0.0.0` command for that database.

### `Schema drift detected`

The database schema does not match the expected schema. Do not force the
stamp. Inspect the differences, fix the schema or the migration, then run
`check` again.

### `Database ... is already stamped at ...`

The database already has a revision. Use `upgrade` instead of `stamp`.

### `Database ... does not exist`

The path passed to `--hidro` or `--client` is wrong. Use the same path that
`hidrocli` uses.

### `hidro-orm: command not found`

Reinstall HidroCLI in the active environment:

```bash
pip install .
```
