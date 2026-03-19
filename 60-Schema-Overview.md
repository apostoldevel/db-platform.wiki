<!-- Wiki page: Section 60 | New section -->

# Schema Overview

The [System](01-System) organizes all database objects across a set of PostgreSQL schemas, each serving a distinct role. This page describes every schema, the database users that operate within them, and the two-layer architecture that separates platform code from application code.

## Database Schemas

### `db` -- All Tables

Every table in the system lives in the `db` schema. You must always use the `db.` prefix when referencing tables directly:

```sql
SELECT * FROM db.object WHERE id = '...';
```

The `db` schema is owned by the `kernel` user and is not part of the default `search_path`, which is why the explicit prefix is required.

### `kernel` -- Core Business Logic

The `kernel` schema contains the internal API: core views and functions that implement business logic. Because `kernel` is included in the `search_path`, functions and views in this schema can be referenced without a prefix:

```sql
-- No prefix needed for kernel functions
SELECT GetUser('admin');
SELECT CreateObject(pParent, pEntity, pClass, pType, pLabel);
```

Functions in `kernel` are the lowest-level programmatic interface. They perform direct validation, data manipulation, and state management. Higher layers (`api`, `rest`) delegate to `kernel` functions.

### `api` -- External API

The `api` schema provides the external application-level API. It contains:

- **Views** that present data in a consumer-friendly format (e.g., `api.user`, `api.object`, `api.notification`)
- **CRUD wrapper functions** that call `kernel` functions with additional access control and input normalization (e.g., `api.add_user`, `api.set_object`, `api.list_document`)
- **`api.sql()`** -- the dynamic query builder used by all `api.list_*` functions for search, filtering, pagination, and field projection

API functions follow consistent naming conventions:

| Pattern | Purpose |
|---------|---------|
| `api.add_*` | Create a new entity (wraps `kernel.Create*`) |
| `api.update_*` | Update an existing entity (wraps `kernel.Edit*`) |
| `api.set_*` | Upsert: create if new, update if existing |
| `api.get_*` | Retrieve a single entity by ID |
| `api.list_*` | List entities with search/filter/pagination (uses `api.sql()`) |
| `api.delete_*` | Delete an entity |

### `rest` -- REST Endpoint Dispatchers

The `rest` schema contains dispatcher functions that route incoming REST requests to the appropriate `api` functions. Each dispatcher handles a group of related endpoints:

```sql
-- Main entry point: routes by first path segment
rest.api(pPath text, pPayload jsonb)

-- Module dispatchers (called by rest.api):
rest.admin(pPath text, pPayload jsonb)    -- /admin/*
rest.object(pPath text, pPayload jsonb)   -- /object/*
rest.workflow(pPath text, pPayload jsonb) -- /workflow/*
-- ...etc.
```

Each dispatcher uses a `CASE`/`WHEN` pattern to match path segments and invoke the corresponding `api` function. All REST requests flow through `rest.api`, which resolves the first URL segment to a registered dispatcher.

### `oauth2` -- OAuth 2.0 Authentication

The `oauth2` schema stores OAuth 2.0 infrastructure: providers, applications, issuers, algorithms, and audiences (OAuth 2.0 clients). It contains 5 tables and is the foundation for the token-based authentication system. Actual token management is handled by the `admin` module's session system.

### `daemon` -- Background Process Functions

The `daemon` schema contains functions called by the C++ application layer (workers and background processes). It provides:

- JWT token validation and refresh
- OAuth 2.0 token endpoint (7 grant types)
- Session open/close operations
- Signed request verification (HMAC-SHA256)
- Event observer dispatch

These functions are not called by application code directly; they are invoked by the C++ server processes (AuthServer, AppServer, MessageServer).

### `http` -- HTTP Request/Response

The `http` schema manages outbound HTTP requests and inbound HTTP logging. It provides a queue-based fetch mechanism: PL/pgSQL code queues an HTTP request, `pg_notify` signals the C++ layer, and the C++ layer executes the request and stores the response.

### `registry` -- Key-Value Configuration

The `registry` schema implements a hierarchical key-value configuration store, similar to the Windows Registry. It provides `RegCreateKey`, `RegOpenKey`, `RegSetValue*`, and `RegGetValue*` functions for storing typed configuration (integer, numeric, datetime, string, boolean).

```sql
-- Write a configuration value
SELECT RegSetValueString(
  RegCreateKey('CURRENT_CONFIG', 'CONFIG\MyModule\Settings'),
  'ApiKey', 'abc123'
);

-- Read it back
SELECT RegGetValueString(
  RegOpenKey('CURRENT_CONFIG', 'CONFIG\MyModule\Settings'),
  'ApiKey'
);
```

### `error` -- Error Catalog (since v1.2.0)

The `error` module provides a centralized, locale-aware error catalog. Every platform error code (`ERR-GGG-CCC` format) is registered in `db.error_catalog` with translations for six locales (en, ru, de, fr, it, es), an HTTP status code group, severity level, and functional category. The `exception` module reads this catalog to produce localized error responses via `GetExceptionStr()`.

Tables: `db.error_catalog`, `db.error_catalog_text`. Functions: `RegisterError()`, `GetErrorCatalogMessage()`, and 5 more CRUD functions. REST route: `/error/*` (get, code, list, count, set).

### `replication` -- Data Synchronization

The `replication` schema supports multi-instance data synchronization. It logs INSERT/UPDATE/DELETE operations on configured tables, provides a relay queue for applying changes on remote instances, and supports bidirectional sync with source tracking.

### `report` -- Report Generation

The `report` schema contains functions for the report framework: form generators (`rfc_*` functions), report routines (`rpc_*` functions), and HTML generation utilities for printable output.

## Database Users and Roles

The system defines one role and four users, each with a specific purpose:

| User/Role | Type | Purpose |
|-----------|------|---------|
| `administrator` | ROLE | Application admin role (WITH CREATEROLE) |
| `kernel` | USER | Database owner; has all privileges on all schemas |
| `admin` | USER | Application administrator; member of `administrator` role |
| `daemon` | USER | Background processing; used by C++ worker processes |
| `apibot` | USER | API bot access; used for automated operations |

The `kernel` user owns all schemas and is used for DDL operations. The `admin` user handles administrative tasks through the REST API. The `daemon` user is the identity under which background processes (MessageServer, TaskScheduler) operate. The `apibot` user performs automated API operations such as substitution during verification workflows.

## Search Path Configuration

The PostgreSQL `search_path` is configured as:

```
search_path = '"$user", kernel, public'
```

This means:
1. The user's own schema is searched first (e.g., `daemon` schema for the daemon user)
2. The `kernel` schema is searched next, making all kernel functions available without prefix
3. The `public` schema is searched last for PostgreSQL extensions (e.g., `pgcrypto`)

All other schemas (`db`, `api`, `rest`, `oauth2`, `http`, `registry`, `replication`, `report`) require explicit prefixes.

## Two-Layer Architecture

The database code is organized into two distinct layers:

```
sql/
  platform/        <-- Framework (reusable core). Do not modify.
  configuration/   <-- Application-specific code. Edit here.
```

### Platform Layer (`sql/platform/`)

The platform is a standalone framework (the [apostoldevel/db-platform](https://github.com/apostoldevel/db-platform) repository). It contains 26 modules loaded in strict dependency order, providing authentication, sessions, workflow engine, entity system, notifications, and more. **Platform code should never be modified directly** -- it is maintained as a separate repository.

### Configuration Layer (`sql/configuration/`)

The configuration layer contains all application-specific code. The `\set dbname` directive in `sql/sets.psql` determines which configuration subdirectory is used (e.g., `example` for the Project Example project). Configuration code extends the platform by:

- Overriding `Do*` hook functions (e.g., `DoLogin`, `DoCreateArea`)
- Registering new entity classes (client, station, subscription, payment, etc.)
- Adding entity-specific tables, views, functions, API endpoints, and REST routes
- Configuring the registry with project-specific settings

### Execution Order

The system supports three installation modes, each with a defined execution order:

| Mode | Command | Execution Order | Data Loss |
|------|---------|----------------|-----------|
| **Install** | `./runme.sh --install` | `platform/create` then `configuration/create` | Yes (drops DB) |
| **Update** | `./runme.sh --update` | `platform/update` then `configuration/update` | No (routines/views only) |
| **Patch** | `./runme.sh --patch` | `platform/patch` then `platform/update` then `configuration/patch` then `configuration/update` | Possible (table DDL) |

Each module has two control files:

- **`create.psql`** -- includes all files: tables, views, routines, API, REST, events, init/seed data
- **`update.psql`** -- includes only replaceable objects: views, routines, API, REST (excludes table DDL and init data)

Day-to-day development uses `--update` after changing routines, views, API, or REST files. Use `--patch` when table DDL changes are needed.
