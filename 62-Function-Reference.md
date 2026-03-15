<!-- Wiki page: Section 62 | New section -->

# Function Reference

The platform contains over 800 PL/pgSQL functions distributed across multiple schemas. This page documents the naming conventions, parameter patterns, function signatures, schema placement rules, and common patterns used throughout the codebase.

## Naming Conventions

### CRUD Functions

| Prefix | Purpose | Example |
|--------|---------|---------|
| `Create*` | Create a new entity. Performs validation, inserts rows, returns the new ID. | `CreateObject(...)`, `CreateUser(...)`, `CreateDocument(...)` |
| `Edit*` | Update an existing entity. Uses COALESCE to support partial updates. | `EditObject(...)`, `EditUser(...)` |
| `Get*` | Retrieve a single value (ID, code, name, etc.). Returns a scalar. | `GetUser('admin')`, `GetObjectState(pObject)` |
| `Delete*` | Remove an entity. May be a soft delete (state change) or a hard delete. | `DeleteObject(pId)`, `DeleteFile(pId)` |
| `Set*` | Upsert: create if new (NULL id), update if existing. | `SetResource(...)`, `SetFormField(...)` |
| `Add*` | Low-level insert, often called by `Create*` functions. | `AddEntity(...)`, `AddPath(...)`, `AddEventLog(...)` |
| `New*` | Generate and insert a new row, typically with auto-generated values. | `NewFile(...)`, `NewVerificationCode(...)`, `NewToken(...)` |

### Action Functions

| Prefix | Purpose | Example |
|--------|---------|---------|
| `Do*` | Execute a workflow state transition action on an object. Also used for configuration hooks (stubs that can be overridden). | `DoEnable(pObject)`, `DoDelete(pObject)`, `DoLogin(pUserId)` |
| `DoTry*` | Exception-safe variant of `Do*` -- catches errors and returns false instead of raising. | `DoTryAction(pObject, pAction)` |

### Event Functions

| Prefix | Purpose | Example |
|--------|---------|---------|
| `Event*` | Event handler called by the workflow engine when an action executes on an entity. Named as `Event{Entity}{Action}`. | `EventObjectCreate(...)`, `EventDocumentEdit(...)`, `EventOutboxSubmit(...)` |

### Initialization Functions

| Prefix | Purpose | Example |
|--------|---------|---------|
| `Init*` | Boot-time initialization: register entities, seed reference data, set up routes. | `InitEntity()`, `InitWorkFlow()`, `InitAPI()`, `InitListen()` |
| `Fill*` | Populate data: seed tables with initial records. | `FillDataBase()`, `FillCalendar(...)` |

### Trigger Functions and Triggers

| Prefix | Purpose | Example |
|--------|---------|---------|
| `ft_*` | Trigger function (the PL/pgSQL function that a trigger invokes). | `ft_object_before_insert()`, `ft_log()` |
| `t_*` | Trigger name (the trigger object on the table). | `t_user_before_insert`, `t_log_after_insert` |

### Check/Validation Functions

| Prefix | Purpose | Example |
|--------|---------|---------|
| `Check*` | Validate a condition and raise an exception if it fails. | `CheckClassAccess(...)`, `CheckSession(...)`, `CheckJsonKeys(...)` |
| `Is*` | Boolean test: returns true/false without raising. | `IsEnabled(pObject)`, `IsAdmin()`, `IsMemberArea(...)` |

## Parameter Prefix Conventions

All function parameters and local variables follow a Hungarian notation-style prefix system:

| Prefix | Type | Example |
|--------|------|---------|
| `p` | Function parameter (any type) | `pParent uuid`, `pType text`, `pIdentifier text` |
| `u` | UUID variable | `uClass uuid`, `uEntity uuid`, `uMethod uuid` |
| `v` | Text/varchar variable | `vCode text`, `vMessage text` |
| `n` | Numeric/integer variable | `nCount integer`, `nLevel integer` |
| `r` or `rec_` | Record variable | `r record`, `rec_object record` |
| `b` | Boolean variable | `bResult boolean` |
| `ar` | Array variable | `arCodes text[]` |

Example function signature:

```sql
CREATE OR REPLACE FUNCTION CreateDocument (
  pParent     uuid,
  pType       uuid,
  pArea       uuid DEFAULT null,
  pPriority   uuid DEFAULT null,
  pLabel      text DEFAULT null,
  pDescription text DEFAULT null
) RETURNS uuid
AS $$
DECLARE
  uId         uuid;
  uClass      uuid;
  nLevel      integer;
  vCode       text;
BEGIN
  -- function body
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

## Function Signature Pattern

All business logic functions follow this template:

```sql
CREATE OR REPLACE FUNCTION FunctionName (
  pParam1   type,
  pParam2   type DEFAULT default_value
) RETURNS return_type
AS $$
DECLARE
  -- local variables with prefixes
BEGIN
  -- function body
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

Key characteristics:

- **`SECURITY DEFINER`** -- functions execute with the privileges of the function owner (`kernel`), not the calling user. This allows fine-grained access control at the function level.
- **`SET search_path = kernel, pg_temp`** -- ensures consistent name resolution regardless of the calling session's `search_path`. The `pg_temp` is included for security (prevents temp schema hijacking).
- **`CREATE OR REPLACE`** -- all functions are idempotent and can be safely re-run during `--update`.

## Function Volatility Markers

Pure-read SQL functions (single `SELECT`, no side effects) should be marked with PostgreSQL volatility and strictness hints:

| Marker | When to Use | Example |
|--------|-------------|---------|
| `STABLE STRICT` | Pure SELECT, no DEFAULT parameters | `GetUser(pLogin text)`, `GetObjectState(pId uuid)` |
| `STABLE` | Pure SELECT, has DEFAULT parameters | `GetReference(pCode text, pEntity text DEFAULT null)` |
| `IMMUTABLE` | Result depends only on arguments, never changes | `null_uuid()`, `IntToStr(pValue, pFormat)` |

**Rules:**
- `STRICT` means the function returns NULL immediately if any argument is NULL. Do **not** use STRICT on functions with DEFAULT parameters -- it would prevent defaults from being applied.
- `STABLE` tells the planner the function returns the same result for the same arguments within a single statement, enabling query optimization.
- Place the marker on the `$$ LANGUAGE sql` line, before `SECURITY DEFINER`:

```sql
CREATE OR REPLACE FUNCTION GetUser (
  pLogin    text
) RETURNS   uuid
AS $$
  SELECT id FROM db.user WHERE username = pLogin;
$$ LANGUAGE sql STABLE STRICT
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

- Functions that perform INSERT/UPDATE/DELETE (e.g., `ClearMethodStack`) must **not** be marked STABLE.

## Schema Placement Rules

Functions are distributed across schemas based on their role:

### `kernel` Schema -- Internal API

Core business logic functions that perform direct data manipulation. These are the "engine" of the platform.

- Receive strongly-typed parameters (uuid, text, integer)
- Perform validation and raise exceptions on failure
- Directly query and modify `db.*` tables
- Return scalar values, records, or `SETOF` rows
- Accessible only to `kernel` user and functions with `SECURITY DEFINER`

### `api` Schema -- External API

Application-level wrapper functions that provide a safe interface for external callers.

- Accept more flexible inputs (e.g., text codes instead of UUIDs, with internal resolution)
- Apply access control checks (e.g., `CheckObjectAccess`)
- Return views (e.g., `SETOF api.object`) rather than raw table data
- Handle input normalization (e.g., decode base64, resolve locale codes)

Common `api` function patterns:

| Pattern | Purpose | Implementation |
|---------|---------|----------------|
| `api.add_*(...)` | Create entity | Calls `kernel.Create*`, returns row from api view |
| `api.update_*(...)` | Update entity | Calls `kernel.Edit*` |
| `api.set_*(...)` | Upsert | If id is NULL, calls `api.add_*`; else calls `api.update_*` |
| `api.get_*(pId)` | Get by ID | Queries api view with access check |
| `api.list_*(pSearch, pFilter, pLimit, pOffSet, pOrderBy)` | List with pagination | Calls `api.sql()` for dynamic query generation |
| `api.count_*(pSearch, pFilter)` | Count matching rows | Calls `api.sql()` with `'["count(id)"]'` fields |
| `api.delete_*(pId)` | Delete | Calls `kernel.Delete*` or executes state change |

### `rest` Schema -- REST Dispatchers

Functions that parse incoming REST paths and dispatch to `api` functions.

```sql
CREATE OR REPLACE FUNCTION rest.entity_name (
  pPath     text,
  pPayload  jsonb
) RETURNS SETOF json
AS $$
DECLARE
  r         record;
  arKeys    text[];
BEGIN
  CASE lower(pPath)
  WHEN '/entity/count' THEN

    FOR r IN SELECT * FROM api.count_entity(pPayload->'search', pPayload->'filter') AS count
    LOOP
      RETURN NEXT row_to_json(r);
    END LOOP;

  WHEN '/entity/get' THEN

    FOR r IN SELECT * FROM api.get_entity(pPayload->>'id')
    LOOP
      RETURN NEXT row_to_json(r);
    END LOOP;

  WHEN '/entity/list' THEN

    FOR r IN SELECT * FROM api.list_entity(
      pPayload->>'search',
      pPayload->>'filter',
      pPayload->>'limit',
      pPayload->>'offset',
      pPayload->>'orderby'
    )
    LOOP
      RETURN NEXT row_to_json(r);
    END LOOP;

  -- ... more WHEN clauses

  ELSE
    PERFORM RouteNotFound();
  END CASE;

  RETURN;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

### `daemon` Schema -- C++ Interface

Functions called by the C++ application layer. They handle JWT validation, session management, OAuth 2.0 token exchange, and signed request processing.

### `report` Schema -- Report Functions

Form generators (`rfc_*`) and report routines (`rpc_*`) for the report framework.

## The `api.sql()` Dynamic Query Builder

The `api.sql()` function is used by every `api.list_*` function to generate dynamic SQL from JSONB search criteria:

```sql
api.sql(pSchema, pTable, pFields, pSearch, pFilter, pLimit, pOffSet, pOrderBy) -> text
```

**Search format** (JSONB array):

```json
[
  {"condition": "AND", "field": "name", "compare": "LKE", "value": "test%"},
  {"condition": "AND", "field": "status", "compare": "EQL", "value": "enabled"}
]
```

**Compare operators:**

| Code | SQL Operator | Meaning |
|------|-------------|---------|
| `EQL` | `=` | Equal |
| `NEQ` | `<>` | Not equal |
| `LSS` | `<` | Less than |
| `LEQ` | `<=` | Less or equal |
| `GTR` | `>` | Greater than |
| `GEQ` | `>=` | Greater or equal |
| `GIN` | `IN` | In set |
| `LKE` | `LIKE` | Pattern match |
| `ISN` | `IS NULL` | Is null |
| `INN` | `IS NOT NULL` | Is not null |

## REST Dispatcher Pattern

Every REST dispatcher follows the same structure:

1. Receive `pPath` (text) and `pPayload` (jsonb)
2. `CASE lower(pPath)` to match the route
3. Extract parameters from `pPayload` using `->>` (text) or `->` (jsonb)
4. Call the corresponding `api.*` function
5. Return results as `SETOF json` via `row_to_json()`
6. Unknown paths fall through to `PERFORM RouteNotFound()`

Routes support both single object and array payloads. The dispatcher checks for arrays and iterates when multiple items are provided.

## Event Handler Pattern

Event handlers are triggered by the workflow engine when an action executes on an object. They follow the naming convention `Event{Entity}{Action}`:

```sql
CREATE OR REPLACE FUNCTION EventDocumentCreate (
  pObject   uuid
) RETURNS void
AS $$
DECLARE
  r         record;
BEGIN
  -- Get the context method and action
  SELECT * INTO r FROM db.method_stack WHERE object = pObject AND method = context_method();

  -- Perform entity-specific logic
  -- ...

  -- Log the event
  PERFORM WriteToEventLog('M', 1000, 'create', 'Document created.', pObject);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

Events are registered during entity initialization:

```sql
PERFORM AddEvent(uClass, GetEventType('parent'), GetAction('create'), 'EventDocumentCreate');
PERFORM AddEvent(uClass, GetEventType('parent'), GetAction('edit'), 'EventDocumentEdit');
```

The three event types control how events are discovered:

| Event Type | Behavior |
|------------|----------|
| `parent` | Inherit from parent class -- the engine walks up the class tree |
| `event` | Direct PL/pgSQL function call (the `text` column is the function name) |
| `plpgsql` | Inline PL/pgSQL code executed via `EXECUTE` |

## Method Execution Flow

When a method executes on an object, the engine follows this sequence:

1. **`ExecuteObjectAction(pObject, pAction, pParams)`** -- entry point, finds the method for the action
2. **`ExecuteMethod(pObject, pMethod, pParams)`** -- pushes onto `method_stack`, calls `ExecuteAction`
3. **`ExecuteAction(pClass, pAction)`** -- finds all events for the action on the class (and parent classes), executes them in sequence order
4. **Event handlers** -- each `Event{Entity}{Action}` function performs entity-specific logic
5. **`ChangeObjectState`** -- if the method has a transition, updates the object's state
6. **`AddNotification`** -- records the state transition in the notification table
