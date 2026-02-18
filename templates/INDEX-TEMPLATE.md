# {Module Name}

> Platform module #{N} | Loaded by `create.psql` line {N}

{One-paragraph description of the module's purpose and role in the platform.}

## Dependencies

| Depends on | Depended by |
|------------|-------------|
| `module_a` | `module_x`  |

## Schemas Used

| Schema | Usage |
|--------|-------|
| `db`   | Tables |
| `kernel` | Core functions |
| `api` | API views and functions |
| `rest` | REST dispatcher |

## Tables

| Table | Description | Key Columns |
|-------|-------------|-------------|
| `db.table_name` | Description | `id uuid PK`, `code text`, ... |

## Views

### kernel schema

| View | Description | Source |
|------|-------------|--------|
| `ViewName` | Description | `db.table_name` |

### api schema

| View | Description | Grants |
|------|-------------|--------|
| `api.view_name` | Description | `administrator` |

## Functions

### kernel schema (core logic)

| Function | Returns | Description |
|----------|---------|-------------|
| `CreateXxx(...)` | `uuid` | Creates a new record |
| `EditXxx(...)` | `void` | Updates existing record |
| `DeleteXxx(...)` | `void` | Deletes record |
| `GetXxx(...)` | `uuid` | Looks up ID by code/name |

### api schema (API layer)

| Function | Returns | Description |
|----------|---------|-------------|
| `api.add_xxx(...)` | `uuid` | Create via API |
| `api.update_xxx(...)` | `void` | Update via API |
| `api.set_xxx(...)` | `SETOF api.xxx` | Upsert via API |
| `api.delete_xxx(...)` | `void` | Delete via API |
| `api.get_xxx(id)` | `SETOF api.xxx` | Get single record |
| `api.list_xxx(search, filter, ...)` | `SETOF api.xxx` | List with filtering |

### Trigger functions

| Function | Fires on | Description |
|----------|----------|-------------|
| `ft_xxx_before_insert()` | `BEFORE INSERT` on `db.xxx` | Description |

## REST Routes

Dispatcher: `rest.{module}(pPath text, pPayload jsonb)`

| Path | Method | Payload Keys | Description |
|------|--------|-------------|-------------|
| `/{module}/entity` | POST | `{key1, key2}` | Get filtered records |
| `/{module}/entity/count` | POST | `{search, filter, reclimit, recoffset, orderby}` | Count records |
| `/{module}/entity/get` | POST | `{id, fields}` | Get single record |
| `/{module}/entity/set` | POST | _from function signature_ | Create or update |
| `/{module}/entity/list` | POST | `{fields, search, filter, reclimit, recoffset, orderby}` | List with pagination |
| `/{module}/entity/delete` | POST | `{id}` | Delete record |

## Events

| Event Function | Trigger | Description |
|---------------|---------|-------------|
| `EventXxxCreate(...)` | After entity creation | Description |
| `EventXxxEdit(...)` | After entity update | Description |

## Init / Seed Data

_Describe what `init.sql` registers: entity types, workflow states, methods, transitions, routes._

## File Manifest

| File | In create | In update | Purpose |
|------|:---------:|:---------:|---------|
| `table.sql` | yes | no | DDL: tables, indexes, triggers |
| `view.sql` | yes | yes | Views in kernel/api schemas |
| `routine.sql` | yes | yes | Core CRUD + helper functions |
| `exception.sql` | yes | yes | Error/exception functions |
| `api.sql` | yes | yes | API schema views + functions |
| `rest.sql` | yes | yes | REST dispatcher |
| `event.sql` | yes | yes | Event handler functions |
| `init.sql` | yes | no | Entity registration + seed data |
| `create.psql` | - | - | Includes all files |
| `update.psql` | - | - | Includes updateable files only |

---

_This INDEX.md follows the [platform documentation template](wiki/templates/INDEX-TEMPLATE.md). Last updated: {date}_
