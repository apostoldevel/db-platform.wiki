<!-- Wiki page: Section 70 | New section -->

# Configuration Developer Guide

## What is a Configuration?

A **Configuration** is the application-specific layer that sits on top of the Platform. The Platform (`sql/platform/`) provides the reusable infrastructure -- authentication, workflow engine, entity system, notifications, sessions, and more. The Configuration (`sql/configuration/<dbname>/`) provides the business logic specific to your application: custom entities, REST endpoints, event handlers, seed data, and project settings.

The relationship is:

```
sql/
  platform/          <-- Framework layer (DO NOT edit)
  configuration/
    campuscors/      <-- Your application layer (edit here)
```

When the database is installed or updated, Platform files execute first, then Configuration files. This means your Configuration can rely on all Platform tables, functions, views, and types being available.

## How sets.psql Selects the Configuration

The file `sql/sets.psql` contains a `\set dbname` directive that determines which Configuration directory is used:

```sql
\encoding UTF8

-- Database name:
\set dbname campuscors

-- Environment variables:
\ir .env.psql

-- Other settings:
SET plpgsql.extra_warnings TO 'shadowed_variables';
SET search_path TO "$user", kernel, public;
```

The `\set dbname` value maps directly to the directory name under `sql/configuration/`. When you create a new project, you:

1. Create `sql/configuration/myproject/`
2. Set `\set dbname myproject` in `sql/sets.psql`

All `\ir ./:dbname/create.psql` references in the top-level files resolve to your Configuration directory.

## The .env.psql File for Secrets and Settings

The file `sql/.env.psql` stores passwords and project-specific configuration as PostgreSQL session variables. These are used during installation/initialization:

```sql
-- Database user passwords:
\set kernel 'kernel-password'
\set admin 'admin-password'
\set daemon 'daemon-password'
\set apibot 'apibot-password'

SELECT set_config('password.admin', :'admin', false);
SELECT set_config('password.daemon', :'daemon', false);
SELECT set_config('password.apibot', :'apibot', false);

-- Project settings:
SELECT set_config('project.id', 'myprojectid', false);
SELECT set_config('project.code', 'my-project', false);
SELECT set_config('project.name', 'My Project', false);
SELECT set_config('project.domain', 'myproject.com', false);
SELECT set_config('project.url', 'https://myproject.com', false);
SELECT set_config('project.locale', 'en', false);
SELECT set_config('project.currency', 'USD', false);

-- Company settings:
SELECT set_config('company.code', '1234567890', false);
SELECT set_config('company.name', 'My Company Inc.', false);
SELECT set_config('company.email', 'info@myproject.com', false);

-- OAuth2 secrets:
SELECT set_config('secret.service', 'random-secret-here', false);
SELECT set_config('secret.web', 'random-secret-here', false);
```

These `set_config` values are read by `InitConfiguration()` using `current_setting('project.name')` and stored into the registry via `RegSetValueString()`.

## Directory Structure Convention

A complete Configuration directory has this structure:

```
configuration/myproject/
  create.psql           -- Master create script (includes everything)
  update.psql           -- Master update script (excludes tables/init)
  patch.psql            -- Master patch script (includes DDL patches)
  init.sql              -- InitConfiguration() + FillDataBase()
  routine.sql           -- Top-level utility functions
  oauth2.sql            -- OAuth2 audience registration
  make.psql             -- Optional: additional make-time scripts

  admin/                -- Admin function overrides (DoLogin, DoLogout, etc.)
    create.psql
    update.psql
    do.sql

  entity/               -- Entity definitions
    create.psql
    update.psql
    init.sql            -- InitConfigurationEntity()
    object/
      create.psql
      update.psql
      event.sql         -- Configuration-level event overrides
      report.sql        -- Report definitions
      document/         -- Document entities
        create.psql
        event.sql
        client/         -- Each entity has its own directory
          create.psql
          update.psql
          table.sql
          view.sql
          routine.sql
          api.sql
          rest.sql
          event.sql
          init.sql
      reference/        -- Reference entities
        create.psql
        region/
          create.psql
          update.psql
          table.sql
          view.sql
          routine.sql
          api.sql
          rest.sql
          event.sql
          init.sql

  api/                  -- API event callbacks and utilities
    create.psql
    update.psql

  observer/             -- Observer pattern configuration
    create.psql
    update.psql

  ntrip/                -- Domain-specific modules (optional)
    create.psql
    update.psql

  priority/             -- Priority configuration overrides
    create.psql
    update.psql

  report/               -- Report definitions
    create.psql
    update.psql

  confirmation/         -- Email/phone confirmation overrides
    create.psql
    update.psql

  patch/                -- DDL patch scripts
    patch.psql

  preload/              -- Data preload scripts
```

## The create.psql / update.psql / patch.psql Pattern

### create.psql -- Full Installation

The `create.psql` at the Configuration root includes everything in dependency order. It runs during `./runme.sh --install` and `./runme.sh --make`:

```sql
\echo [M] Creating configuration...

\echo [M] call admin
\ir './admin/create.psql'

\echo [M] call entity
\ir './entity/create.psql'

\echo [M] call priority
\ir './priority/create.psql'

\echo [M] call api
\ir './api/create.psql'

\echo [M] call report
\ir './report/create.psql'

\echo [M] call observer
\ir './observer/create.psql'

\echo [M] call confirmation
\ir './confirmation/create.psql'

\echo [M] call oauth2.sql
\ir oauth2.sql

\echo [M] call routine.sql
\ir routine.sql

\echo [M] call init.sql
\ir init.sql
```

Key points:
- `admin/` comes first because other modules may need the overridden admin functions
- `entity/` loads all table DDL, views, routines, API functions, REST dispatchers, event handlers, and init functions
- `init.sql` comes last because `InitConfiguration()` calls all the entity init functions

### update.psql -- Safe Routine Update

The `update.psql` excludes `table.sql` and `init.sql` files, so it is safe to run without data loss. It runs during `./runme.sh --update`:

```sql
\echo [M] Updating configuration...

\echo [M] call admin
\ir './admin/update.psql'

\echo [M] call entity
\ir './entity/update.psql'

\echo [M] call priority
\ir './priority/update.psql'

\echo [M] call api
\ir './api/update.psql'

\echo [M] call report
\ir './report/update.psql'

\echo [M] call observer
\ir './observer/update.psql'

\echo [M] call confirmation
\ir './confirmation/update.psql'

\echo [M] call routine.sql
\ir routine.sql
```

### patch.psql -- Table Modifications

The `patch.psql` includes DDL changes (ALTER TABLE, new tables) that need to run before the update:

```sql
\echo [M] patch.psql

\echo [M] call patch
\ir './patch/patch.psql'
```

The top-level execution order for `--patch` is:
```
platform/patch.psql -> platform/update.psql -> configuration/patch.psql -> configuration/update.psql
```

## Execution Chain

The top-level `sql/install.psql` orchestrates the full installation:

```sql
\ir sets.psql
\ir kernel.psql              -- Create database and roles
\connect :dbname kernel
\ir sets.psql
\ir './platform/create.psql'       -- Platform DDL + routines
\ir './configuration/create.psql'  -- Configuration DDL + routines
\ir kladr.psql
\connect :dbname admin
\ir sets.psql
\ir './platform/init.sql'          -- Platform seed data
\ir './configuration/init.sql'     -- Configuration seed data
```

The `sql/configuration/init.sql` file bootstraps the Configuration:

```sql
SELECT SignIn(CreateSystemOAuth2(), 'admin', :'admin');
SELECT InitConfiguration();
SELECT SignOut();
```

This signs in as admin, runs `InitConfiguration()` (defined in your Configuration's `init.sql`), then signs out.

## How InitConfiguration() Chains Everything Together

The `InitConfiguration()` function in your Configuration's `init.sql` is the central orchestrator for seed data. Here is the pattern from Campus CORS:

```sql
CREATE OR REPLACE FUNCTION InitConfiguration()
RETURNS void
AS $$
BEGIN
  -- 1. Set up registry values from project settings
  PERFORM RegSetValueString('CURRENT_CONFIG', 'CONFIG\System', 'LocaleCode',
    current_setting('project.locale'));
  PERFORM RegSetValueString('CURRENT_CONFIG', 'CONFIG\CurrentProject', 'Name',
    current_setting('project.name'));
  PERFORM RegSetValueString('CURRENT_CONFIG', 'CONFIG\CurrentProject', 'Host',
    current_setting('project.url'));
  -- ... more registry settings ...

  -- 2. Set the locale
  PERFORM SetSessionLocale('ru');

  -- 3. Initialize all entities (creates classes, types, events, methods, transitions)
  PERFORM InitConfigurationEntity();

  -- 4. Initialize reference data
  PERFORM InitCountry();
  PERFORM InitCurrency();
  PERFORM InitRegion();

  -- 5. Fill database with seed data (groups, interfaces, companies, etc.)
  PERFORM FillDataBase();
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

`InitConfigurationEntity()` (in `entity/init.sql`) registers every entity's class hierarchy:

```sql
CREATE OR REPLACE FUNCTION InitConfigurationEntity()
RETURNS void
AS $$
DECLARE
  uParent uuid;
BEGIN
  -- Documents (extend 'document' class)
  uParent := GetClass('document');

    PERFORM CreateEntityClient(uParent);
    PERFORM CreateEntityDevice(uParent);
    PERFORM CreateEntityStation(GetClass('device'));  -- child of device
    -- ... more document entities ...

  -- References (extend 'reference' class)
  uParent := GetClass('reference');

    PERFORM CreateEntityRegion(uParent);
    PERFORM CreateEntityCurrency(uParent);
    -- ... more reference entities ...
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

## Creating a New Configuration from Scratch

### Step 1: Create the directory structure

```
sql/configuration/myproject/
  create.psql
  update.psql
  patch.psql
  init.sql
  routine.sql
  oauth2.sql
  admin/
    create.psql
    update.psql
  entity/
    create.psql
    update.psql
    init.sql
    object/
      create.psql
      update.psql
  api/
    create.psql
    update.psql
  observer/
    create.psql
    update.psql
  patch/
    patch.psql
```

### Step 2: Set the database name

In `sql/sets.psql`:
```sql
\set dbname myproject
```

### Step 3: Configure .env.psql

Set your passwords, project name, domain, company details, and OAuth2 secrets.

### Step 4: Write InitConfiguration()

In `init.sql`, write your `InitConfiguration()` that:
1. Configures registry values
2. Calls `InitConfigurationEntity()`
3. Initializes reference data
4. Calls `FillDataBase()` for seed data

### Step 5: Write InitConfigurationEntity()

In `entity/init.sql`, register each entity by calling its `CreateEntity*` function with the appropriate parent class.

### Step 6: Add entities

For each business entity, create a directory under `entity/object/document/` or `entity/object/reference/` and follow the entity file convention (see [71-Creating-Entity](71-Creating-Entity.md)).

### Step 7: Install

```bash
cd db
./runme.sh --make    # First time: creates users + full install
```

For subsequent development:
```bash
./runme.sh --update  # Safe: updates routines and views only
./runme.sh --patch   # When table DDL changes are needed
```
