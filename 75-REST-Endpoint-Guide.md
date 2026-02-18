<!-- Wiki page: Section 75 | New section -->

# REST Endpoint Guide

Every entity exposes its API through a REST dispatcher function in the `rest` schema. This guide covers the function signature, routing pattern, standard routes, batch support, field projection, and dynamic method delegation.

## Function Signature

Every REST dispatcher follows this exact signature:

```sql
CREATE OR REPLACE FUNCTION rest.myentity (
  pPath       text,
  pPayload    jsonb default null
) RETURNS     SETOF json
AS $$
```

- `pPath` -- the URL path (e.g., `'/myentity/get'`, `'/myentity/list'`)
- `pPayload` -- the JSON request body
- Returns `SETOF json` -- each row is one JSON object in the response array

## Boilerplate Structure

Every REST dispatcher starts with the same boilerplate:

```sql
DECLARE
  r           record;
  e           record;

  arKeys      text[];
BEGIN
  IF pPath IS NULL THEN
    PERFORM RouteIsEmpty();
  END IF;

  IF current_session() IS NULL THEN
    PERFORM LoginFailed();
  END IF;

  CASE pPath
  -- routes here ...
  ELSE
    RETURN NEXT ExecuteDynamicMethod(pPath, pPayload);
  END CASE;

  RETURN;
END;
$$ LANGUAGE plpgsql
  SECURITY DEFINER
  SET search_path = kernel, pg_temp;
```

The `CASE pPath` block routes each path to its handler. The `ELSE` clause delegates to `ExecuteDynamicMethod` for workflow actions (enable, disable, delete, restore, drop).

## Standard Routes

Every entity should implement these 6 standard routes:

### 1. `/myentity/type` -- Get available types

Returns the types defined for this entity.

```sql
WHEN '/myentity/type' THEN

  FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(fields jsonb)
  LOOP
    FOR e IN EXECUTE format('SELECT %s FROM api.type($1)', JsonbToFields(r.fields, GetColumns('type', 'api'))) USING GetEntity('myentity')
    LOOP
      RETURN NEXT row_to_json(e);
    END LOOP;
  END LOOP;
```

Note: if the entity shares an entity with a parent class (e.g., `station` shares entity `device`), filter by class:

```sql
USING GetEntity('device'), GetClass('station')
```

### 2. `/myentity/method` -- Get available methods for an object

Returns the methods available for a specific object based on its current state and the user's permissions.

```sql
WHEN '/myentity/method' THEN

  IF pPayload IS NULL THEN
    PERFORM JsonIsEmpty();
  END IF;

  arKeys := array_cat(arKeys, ARRAY['id']);
  PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

  IF jsonb_typeof(pPayload) = 'array' THEN

    FOR r IN SELECT * FROM jsonb_to_recordset(pPayload) AS x(id uuid)
    LOOP
      FOR e IN SELECT * FROM api.get_object_methods(r.id) ORDER BY sequence
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  ELSE

    FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(id uuid)
    LOOP
      FOR e IN SELECT * FROM api.get_object_methods(r.id) ORDER BY sequence
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  END IF;
```

### 3. `/myentity/count` -- Count objects

Returns the count of objects matching optional search/filter criteria.

```sql
WHEN '/myentity/count' THEN

  IF pPayload IS NOT NULL THEN
    arKeys := array_cat(arKeys, ARRAY['search', 'filter', 'reclimit', 'recoffset', 'orderby']);
    PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);
  ELSE
    pPayload := '{}';
  END IF;

  IF jsonb_typeof(pPayload) = 'array' THEN

    FOR r IN SELECT * FROM jsonb_to_recordset(pPayload) AS x(search jsonb, filter jsonb)
    LOOP
      FOR e IN SELECT * FROM api.count_myentity(r.search, r.filter) AS count
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  ELSE

    FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(search jsonb, filter jsonb)
    LOOP
      FOR e IN SELECT * FROM api.count_myentity(r.search, r.filter) AS count
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  END IF;
```

### 4. `/myentity/set` -- Create or update (upsert)

Uses `GetRoutines()` to dynamically discover parameter names and types from the `api.set_myentity` function signature.

```sql
WHEN '/myentity/set' THEN

  IF pPayload IS NULL THEN
    PERFORM JsonIsEmpty();
  END IF;

  arKeys := array_cat(arKeys, GetRoutines('set_myentity', 'api', false));
  PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

  IF jsonb_typeof(pPayload) = 'array' THEN

    FOR r IN EXECUTE format('SELECT row_to_json(api.set_myentity(%s)) FROM jsonb_to_recordset($1) AS x(%s)', array_to_string(GetRoutines('set_myentity', 'api', false, 'x'), ', '), array_to_string(GetRoutines('set_myentity', 'api', true), ', ')) USING pPayload
    LOOP
      RETURN NEXT r;
    END LOOP;

  ELSE

    FOR r IN EXECUTE format('SELECT row_to_json(api.set_myentity(%s)) FROM jsonb_to_record($1) AS x(%s)', array_to_string(GetRoutines('set_myentity', 'api', false, 'x'), ', '), array_to_string(GetRoutines('set_myentity', 'api', true), ', ')) USING pPayload
    LOOP
      RETURN NEXT r;
    END LOOP;

  END IF;
```

The `GetRoutines` function introspects the function signature:
- `GetRoutines('set_myentity', 'api', false)` -- returns parameter names as `text[]`
- `GetRoutines('set_myentity', 'api', true)` -- returns `name type` pairs for record casting
- `GetRoutines('set_myentity', 'api', false, 'x')` -- returns `x.name` prefixed parameter references

### 5. `/myentity/get` -- Get single object by ID

Supports field projection via the `fields` parameter.

```sql
WHEN '/myentity/get' THEN

  IF pPayload IS NULL THEN
    PERFORM JsonIsEmpty();
  END IF;

  arKeys := array_cat(arKeys, ARRAY['id', 'fields']);
  PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

  IF jsonb_typeof(pPayload) = 'array' THEN

    FOR r IN SELECT * FROM jsonb_to_recordset(pPayload) AS x(id uuid, fields jsonb)
    LOOP
      FOR e IN EXECUTE format('SELECT %s FROM api.get_myentity($1)', JsonbToFields(r.fields, GetColumns('myentity', 'api'))) USING r.id
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  ELSE

    FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(id uuid, fields jsonb)
    LOOP
      FOR e IN EXECUTE format('SELECT %s FROM api.get_myentity($1)', JsonbToFields(r.fields, GetColumns('myentity', 'api'))) USING r.id
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  END IF;
```

### 6. `/myentity/list` -- List objects with search/filter/pagination

```sql
WHEN '/myentity/list' THEN

  IF pPayload IS NOT NULL THEN
    arKeys := array_cat(arKeys, ARRAY['fields', 'search', 'filter', 'reclimit', 'recoffset', 'orderby']);
    PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);
  ELSE
    pPayload := '{}';
  END IF;

  FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(fields jsonb, search jsonb, filter jsonb, reclimit integer, recoffset integer, orderby jsonb)
  LOOP
    FOR e IN EXECUTE format('SELECT %s FROM api.list_myentity($1, $2, $3, $4, $5)', JsonbToFields(r.fields, GetColumns('myentity', 'api'))) USING r.search, r.filter, r.reclimit, r.recoffset, r.orderby
    LOOP
      RETURN NEXT row_to_json(e);
    END LOOP;
  END LOOP;
```

## Batch Support (JSON Arrays)

Every route supports both single-object and batch operations. When `pPayload` is a JSON array, the route processes each element:

```sql
IF jsonb_typeof(pPayload) = 'array' THEN
  -- Use jsonb_to_recordset (plural) for arrays
  FOR r IN SELECT * FROM jsonb_to_recordset(pPayload) AS x(id uuid)
  LOOP
    -- process each item
  END LOOP;
ELSE
  -- Use jsonb_to_record (singular) for single objects
  FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(id uuid)
  LOOP
    -- process single item
  END LOOP;
END IF;
```

## Field Projection

The `fields` parameter allows clients to request only specific columns:

```json
{
  "id": "...",
  "fields": ["id", "code", "label"]
}
```

The `JsonbToFields(r.fields, GetColumns('myentity', 'api'))` function:
1. Takes the requested fields array
2. Validates them against `GetColumns('myentity', 'api')` (the actual view columns)
3. Returns a SQL column list string
4. If `fields` is NULL, returns `*`

## Key Validation Pattern

Before processing, validate the payload keys:

```sql
arKeys := array_cat(arKeys, ARRAY['id', 'fields']);
PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);
```

`CheckJsonbKeys` raises an error if the payload contains keys not in `arKeys`. This prevents typos and invalid parameters from being silently ignored.

## Dynamic Method Delegation

The `ELSE` clause at the end of the `CASE` statement handles workflow actions:

```sql
ELSE
  RETURN NEXT ExecuteDynamicMethod(pPath, pPayload);
```

This automatically handles paths like:
- `/myentity/enable` -- executes the `enable` action
- `/myentity/disable` -- executes the `disable` action
- `/myentity/delete` -- executes the `delete` action
- `/myentity/restore` -- executes the `restore` action
- `/myentity/drop` -- executes the `drop` action

And any custom actions registered in the workflow (e.g., `/station/available`, `/station/heartbeat`).

`ExecuteDynamicMethod` extracts the action from the path, looks up the method for the object's class and current state, and executes it.

## Custom Routes

You can add entity-specific routes beyond the standard 6. For example, the Client entity adds:

```sql
WHEN '/client/close' THEN

  IF pPayload IS NULL THEN
    PERFORM JsonIsEmpty();
  END IF;

  arKeys := array_cat(arKeys, ARRAY['id']);
  PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

  FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(id uuid)
  LOOP
    RETURN NEXT json_build_object('success', api.close_client(r.id));
  END LOOP;

WHEN '/client/balance' THEN

  IF pPayload IS NULL THEN
    PERFORM JsonIsEmpty();
  END IF;

  arKeys := array_cat(arKeys, ARRAY['id']);
  PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

  FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(id uuid)
  LOOP
    RETURN NEXT api.get_client_balance(r.id);
  END LOOP;
```

## Registering the Route

In the entity's `init.sql`, register the route so the Platform's HTTP router knows about it:

```sql
PERFORM RegisterRoute('myentity', AddEndpoint('SELECT * FROM rest.myentity($1, $2);'));
```

This maps the URL prefix `/myentity/*` to the `rest.myentity` function.

## Error Handling

Errors are handled by the Platform's exception system. If a function raises an exception (via `PERFORM SomeError()` or `RAISE EXCEPTION`), the REST layer catches it and returns a standard error response. You do not need explicit error handling in the REST dispatcher -- just ensure your API and kernel functions raise appropriate exceptions.

Common error functions:
- `RouteIsEmpty()` -- path is NULL
- `LoginFailed()` -- no valid session
- `JsonIsEmpty()` -- payload is NULL when required
- `ObjectNotFound(entity, field, value)` -- object does not exist
- `AccessDenied()` -- insufficient permissions
- `IncorrectClassType()` -- wrong type for the operation

## Complete Template

For a quick start, copy the template below and replace `myentity` with your entity name:

Replace all occurrences of:
- `myentity` with your entity name (lowercase)
- `MyEntity` with your entity name (PascalCase, for display)
- `set_myentity` with `set_` + your entity name
- `get_myentity` with `get_` + your entity name
- `count_myentity` with `count_` + your entity name
- `list_myentity` with `list_` + your entity name

The 6 standard routes (`type`, `method`, `count`, `set`, `get`, `list`) plus the `ELSE` dynamic method delegation will give you a fully functional REST API.
