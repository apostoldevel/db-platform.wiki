<!-- Wiki page: Section 80 | New section -->

# Installation and Database Management

This guide covers setting up the PostgreSQL database for a project built on the Platform.

## Prerequisites

- **PostgreSQL 12+** (tested up to 18)
- `sudo` access to the `postgres` system user
- The `psql` command-line client

## Database Users

The Platform requires several database roles. Create them during first-time setup (`--init`):

| User | Purpose | Default Password |
|------|---------|-----------------|
| `kernel` | Schema owner, DDL operations | `kernel` |
| `admin` | Application administrator | `admin` |
| `daemon` | Background process operations | `daemon` |

Configure `~/.pgpass` for password-free access:

```
*:*:*:kernel:kernel
*:*:*:admin:admin
*:*:*:daemon:daemon
```

## PostgreSQL Configuration

Add to `postgresql.conf`:

```
search_path = '"$user", kernel, public'
```

This ensures that functions in the `kernel` schema are accessible without a prefix.

## Directory Structure

```
db/
  runme.sh            ← Interactive menu / CLI entry point
  install.sh          ← Low-level installer (called by runme.sh)
  log/                ← Execution logs (init.log, install.log, etc.)
  sql/
    sets.psql         ← Database name, encoding, search_path, KLADR paths
    .env.psql         ← Passwords, secrets, OAuth2 keys, project settings
    init.psql         ← First-time: create users + install
    install.psql      ← Drop/create DB, platform + configuration
    create.psql       ← Drop/create DB without data seeding
    update.psql       ← Safe: update routines and views only
    patch.psql        ← Update tables + routines + views
    database.psql     ← Create empty database only
    api.psql          ← Drop/recreate api schema only
    platform/         ← Framework code (DO NOT EDIT)
      create.psql     ← Loads all 25 modules in order
      update.psql     ← Re-applies updateable files only
      patch.psql      ← Applies table patches then update
    configuration/    ← Application-specific code (EDIT HERE)
      {dbname}/       ← Named by \set dbname in sets.psql
        create.psql
        update.psql
        patch.psql
```

## Commands

All commands run from the `db/` directory:

### Interactive Menu

```bash
./runme.sh
```

Presents a menu with all available options.

### Command-Line Options

| Command | Safe? | Description |
|---------|:-----:|-------------|
| `./runme.sh --init` | **DESTRUCTIVE** | First-time setup: creates users, database, schemas, tables, views, routines, and seeds data |
| `./runme.sh --install` | **DESTRUCTIVE** | Drops and recreates DB with full data seeding |
| `./runme.sh --create` | **DESTRUCTIVE** | Drops and recreates DB without data seeding |
| `./runme.sh --update` | Safe | Updates routines and views only (no data loss) |
| `./runme.sh --patch` | Safe | Updates tables, routines, and views (runs patch scripts first) |
| `./runme.sh --database` | **DESTRUCTIVE** | Creates an empty database |
| `./runme.sh --api` | Partial | Drops and recreates only the `api` schema |
| `./runme.sh --kladr` | Safe | Loads Russian address classifier data |

### Day-to-Day Development

```bash
# After changing routines, views, api.sql, or rest.sql files:
./runme.sh --update

# After changing table DDL (table.sql or patch.sql):
./runme.sh --patch

# Full reinstall (WARNING: loses all data):
./runme.sh --install
```

## Execution Flow

Under the hood, `install.sh` runs:

```bash
sudo -u postgres -H psql -d template1 -f sql/<script>.psql
```

Each `.psql` script connects to `template1`, creates/selects the database, then loads files in order:

### Install Flow

```
install.psql
  → sets.psql              (set database name, encoding)
  → .env.psql              (set passwords, secrets)
  → DROP/CREATE DATABASE
  → CREATE SCHEMAS (db, kernel, api, rest, oauth2, daemon, http, registry, replication, report)
  → platform/create.psql   (25 modules in strict order)
  → configuration/create.psql (application-specific)
  → .env.psql              (re-apply settings)
```

### Update Flow

```
update.psql
  → sets.psql
  → .env.psql
  → platform/update.psql   (re-applies routine.sql, view.sql, api.sql, rest.sql, event.sql, search.sql)
  → configuration/update.psql
  → .env.psql
```

### Patch Flow

```
patch.psql
  → sets.psql
  → .env.psql
  → platform/patch.psql    (applies table patches)
  → platform/update.psql
  → configuration/patch.psql
  → configuration/update.psql
  → .env.psql
```

## Configuration File: sets.psql

Key settings:

```sql
\set dbname campuscors      -- Database name (selects configuration directory)
\set encoding 'UTF-8'       -- Database encoding
```

## Configuration File: .env.psql

Contains sensitive data (not committed to git):

```sql
-- Database user passwords
SELECT set_config('admin.password', 'admin', false);
SELECT set_config('daemon.password', 'daemon', false);

-- OAuth2 settings
SELECT set_config('oauth2.audience', 'https://your-domain.com', false);
SELECT set_config('oauth2.secret', 'your-secret-key', false);

-- Project-specific settings
SELECT set_config('project.name', 'My Project', false);
```

## Logs

All execution logs are saved to `db/log/`:

| Log File | Created By |
|----------|-----------|
| `init.log` | `--init` |
| `install.log` | `--install` |
| `create.log` | `--create` |
| `update.log` | `--update` |
| `patch.log` | `--patch` |
| `api.log` | `--api` |

Check logs for errors after any operation:

```bash
cat log/update.log
```

## Docker Setup

For Docker-based deployments, the database is typically initialized via:

```yaml
# docker-compose.yaml
postgres:
  image: postgres:16
  environment:
    POSTGRES_PASSWORD: postgres
  volumes:
    - pgdata:/var/lib/postgresql/data
```

Then run database setup from the backend container or host:

```bash
docker compose exec backend bash -c "cd db && ./runme.sh --init"
```

## Troubleshooting

**"Role does not exist"** — Run `--init` first to create database users.

**"Database does not exist"** — Run `--install` or `--database` to create the database.

**"Permission denied"** — Ensure `~/.pgpass` is configured and has mode `0600`.

**"Function does not exist"** — Run `--update` to reload all functions.

**"Column does not exist"** — Run `--patch` to apply table structure changes.

**Logs show errors but script exits 0** — Check `db/log/<script>.log` for PostgreSQL NOTICE/ERROR messages. The `set -e` flag in `install.sh` stops on first error.
