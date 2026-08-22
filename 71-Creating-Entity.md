<!-- Wiki page: Section 71 | New section -->

# Creating an Entity -- Complete Tutorial

This tutorial walks through every file needed to add a new entity to a Configuration. By following these steps, an AI agent or developer can create a fully functional entity with REST API, workflow integration, and event handling.

## Overview: The Entity File Convention

Every entity lives in its own directory and contains up to 10 files:

| File | In create.psql | In update.psql | Purpose |
|------|:--------------:|:--------------:|---------|
| `table.sql` | yes | **no** | DDL: CREATE TABLE, indexes, triggers |
| `view.sql` | yes | yes | CREATE OR REPLACE VIEW (3 views) |
| `exception.sql` | yes | yes | Custom exception/error functions |
| `routine.sql` | yes | yes | Core logic: Create*, Edit*, Get* |
| `api.sql` | yes | yes | API schema views + CRUD wrappers |
| `rest.sql` | yes | yes | REST dispatcher function |
| `event.sql` | yes | yes | Event handler functions |
| `init.sql` | yes | **no** | Class/type/event/method/transition registration |
| `create.psql` | -- | -- | Includes all files for fresh install |
| `update.psql` | -- | -- | Includes everything except table.sql and init.sql |

The critical distinction: `table.sql` and `init.sql` only run during installation (`--install`/`--make`). All other files are safe to re-run during `--update`.

## Step 0: Choose Parent Class

Every entity extends either `document` or `reference`:

- **Document** -- for business objects with lifecycle, area-based access, priority, and rich metadata. Examples: client, invoice, payment, device, order.
- **Reference** -- for lookup/catalog data with code, name, and description (localized). Examples: region, currency, country, category.

See [72-Creating-Document](72-Creating-Document.md) and [73-Creating-Reference](73-Creating-Reference.md) for parent-specific details.

For this tutorial, we will create a generic entity called `sensor` as a Document.

## Step 1: Create Directory Structure

```
entity/object/document/sensor/
  create.psql
  update.psql
  table.sql
  view.sql
  routine.sql
  api.sql
  rest.sql
  event.sql
  init.sql
```

## Step 2: Write table.sql

The table extends the parent via a foreign key. The BEFORE INSERT trigger copies the parent's ID to the entity's ID, ensuring they share the same UUID.

```sql
--------------------------------------------------------------------------------
-- db.sensor -------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE TABLE db.sensor (
    id              uuid PRIMARY KEY,
    document        uuid NOT NULL REFERENCES db.document(id) ON DELETE CASCADE,
    code            text NOT NULL,
    value           numeric,
    unit            text,
    metadata        jsonb
);

--------------------------------------------------------------------------------

COMMENT ON TABLE db.sensor IS 'Sensor.';

COMMENT ON COLUMN db.sensor.id IS 'Identifier';
COMMENT ON COLUMN db.sensor.document IS 'Document';
COMMENT ON COLUMN db.sensor.code IS 'Sensor code';
COMMENT ON COLUMN db.sensor.value IS 'Current value';
COMMENT ON COLUMN db.sensor.unit IS 'Unit of measurement';
COMMENT ON COLUMN db.sensor.metadata IS 'Additional data';

--------------------------------------------------------------------------------

CREATE UNIQUE INDEX ON db.sensor (code);
CREATE INDEX ON db.sensor (document);

--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION db.ft_sensor_insert()
RETURNS trigger AS $$
BEGIN
  IF NEW.id IS NULL THEN
    SELECT NEW.document INTO NEW.id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------

CREATE TRIGGER t_sensor_insert
  BEFORE INSERT ON db.sensor
  FOR EACH ROW
  EXECUTE PROCEDURE db.ft_sensor_insert();
```

Key rules:
- The `id` column is the PRIMARY KEY and always equals the parent's ID
- The FK to `db.document(id)` uses `ON DELETE CASCADE`
- The BEFORE INSERT trigger copies `document` to `id` if `id` is NULL
- Table comments are required (historically in Russian, but English is acceptable)
- Add appropriate indexes for lookup columns

## Step 3: Write view.sql (3 Views)

Every entity needs exactly 3 views in the `kernel` schema:

### View 1: `Sensor` -- Basic data view

Joins the entity table with its parent and related lookups. Used internally.

```sql
--------------------------------------------------------------------------------
-- Sensor ----------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE VIEW Sensor (Id, Document,
  Type, TypeCode, TypeName, TypeDescription,
  Code, Label, Description, Value, Unit, Metadata
) AS
  SELECT t.id, t.document,
         o.type, y.code, ty.name, ty.description,
         t.code, ot.label, dt.description, t.value, t.unit, t.metadata
    FROM db.sensor t INNER JOIN db.object          o ON o.id = t.document
                      LEFT JOIN db.object_text    ot ON ot.object = t.document AND ot.locale = current_locale()
                      LEFT JOIN db.document_text  dt ON dt.document = t.document AND dt.locale = current_locale()

                     INNER JOIN db.type            y ON y.id = o.type
                      LEFT JOIN db.type_text      ty ON ty.type = y.id AND ty.locale = current_locale();

GRANT SELECT ON Sensor TO administrator;
```

### View 2: `AccessSensor` -- Access-filtered list of IDs

Answers one question: **which object ids may the current user read?** It returns
a single column, `object`, and nothing else.

```sql
--------------------------------------------------------------------------------
-- AccessSensor ----------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE VIEW AccessSensor
AS
WITH _membergroup AS (
  SELECT current_userid() AS userid UNION SELECT userid FROM db.member_group WHERE member = current_userid()
) SELECT object
    FROM db.aou t INNER JOIN _membergroup m ON t.userid = m.userid
   WHERE t.entity = GetEntity('sensor')
   GROUP BY object
  HAVING (bit_or(t.allow) & ~bit_or(t.deny)) & B'100' = B'100';

GRANT SELECT ON AccessSensor TO administrator;
```

Three details are load-bearing -- copy them exactly:

- **Filter on `db.aou.entity`, not by joining the entity table.** That column is
  denormalised precisely for this, and indexed by `db.aou (entity, userid, mask)`.
- **Aggregate the mask, do not test it per row.** `bit_or(allow) & ~bit_or(deny)`
  unions the user's own entry with those of every group they belong to, so a deny
  in one group overrides an allow in another.
- **Test the bit, never compare the mask.** `& B'100' = B'100'` passes everyone
  who may read. `WHERE a.mask = B'100'` is a different, wrong condition: it
  excludes every user whose mask is wider -- including the **owner**, whose
  `B'111'` row is inserted automatically by `t_object_after_insert`.

Note what this view is *not* used for: it is **never** joined into
`ObjectSensor`. See View 3 and the `api.sensor` section below.

### View 3: `ObjectSensor` -- Full object view with all metadata

Joins everything: entity data, object metadata, entity/class/type info, state, owner, operator, area, scope. This is the view that `api.sensor` is based on.

```sql
--------------------------------------------------------------------------------
-- ObjectSensor ----------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE VIEW ObjectSensor (Id, Object, Parent,
  Entity, EntityCode, EntityName,
  Class, ClassCode, ClassLabel,
  Type, TypeCode, TypeName, TypeDescription,
  Code, Label, Description, Value, Unit, Metadata,
  StateType, StateTypeCode, StateTypeName,
  State, StateCode, StateLabel, LastUpdate,
  Owner, OwnerCode, OwnerName, Created,
  Oper, OperCode, OperName, OperDate,
  Area, AreaCode, AreaName, AreaDescription,
  Scope, ScopeCode, ScopeName, ScopeDescription
)
AS
  SELECT t.id, d.object, o.parent,
         o.entity, e.code, et.name,
         o.class, ct.code, ctt.label,
         o.type, y.code, ty.name, ty.description,
         t.code, ot.label, dt.description, t.value, t.unit, t.metadata,
         o.state_type, st.code, stt.name,
         o.state, s.code, sst.label, o.udate,
         o.owner, w.username, w.name, o.pdate,
         o.oper, u.username, u.name, o.ldate,
         d.area, a.code, a.name, a.description,
         o.scope, sc.code, sc.name, sc.description
    FROM db.sensor t INNER JOIN db.document          d ON t.document = d.id
                      LEFT JOIN db.document_text    dt ON dt.document = d.id AND dt.locale = current_locale()

                     INNER JOIN db.object            o ON t.document = o.id
                      LEFT JOIN db.object_text      ot ON ot.object = o.id AND ot.locale = current_locale()

                     INNER JOIN db.entity            e ON o.entity = e.id
                      LEFT JOIN db.entity_text      et ON et.entity = e.id AND et.locale = current_locale()

                     INNER JOIN db.class_tree       ct ON o.class = ct.id
                      LEFT JOIN db.class_text      ctt ON ctt.class = ct.id AND ctt.locale = current_locale()

                     INNER JOIN db.type              y ON o.type = y.id
                      LEFT JOIN db.type_text        ty ON ty.type = y.id AND ty.locale = current_locale()

                     INNER JOIN db.state_type       st ON o.state_type = st.id
                      LEFT JOIN db.state_type_text stt ON stt.type = st.id AND stt.locale = current_locale()

                     INNER JOIN db.state             s ON o.state = s.id
                      LEFT JOIN db.state_text      sst ON sst.state = s.id AND sst.locale = current_locale()

                     INNER JOIN db.user              w ON o.owner = w.id
                     INNER JOIN db.user              u ON o.oper = u.id

                     INNER JOIN DocumentAreaTree     a ON d.area = a.id
                     INNER JOIN db.scope            sc ON o.scope = sc.id;

GRANT SELECT ON ObjectSensor TO administrator;
```

Note for Document entities: the ObjectView joins `db.document` (for `area`) and uses `DocumentAreaTree`. Reference entities join `db.reference` instead and have no area columns.

## Step 4: Write routine.sql (CRUD Functions)

Every entity needs at minimum: `Create*`, `Edit*`, `Get*`.

```sql
--------------------------------------------------------------------------------
-- CreateSensor ----------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION CreateSensor (
  pParent       uuid,
  pType         uuid,
  pCode         text,
  pLabel        text default null,
  pDescription  text default null,
  pValue        numeric default null,
  pUnit         text default null,
  pMetadata     jsonb default null
) RETURNS       uuid
AS $$
DECLARE
  uDocument     uuid;
  uClass        uuid;
  uMethod       uuid;
BEGIN
  SELECT class INTO uClass FROM db.type WHERE id = pType;

  IF GetEntityCode(uClass) <> 'sensor' THEN
    PERFORM IncorrectClassType();
  END IF;

  uDocument := CreateDocument(pParent, pType, pLabel, pDescription);

  INSERT INTO db.sensor (id, document, code, value, unit, metadata)
  VALUES (uDocument, uDocument, pCode, pValue, pUnit, pMetadata);

  uMethod := GetMethod(uClass, GetAction('create'));
  PERFORM ExecuteMethod(uDocument, uMethod);

  RETURN uDocument;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- EditSensor ------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EditSensor (
  pId           uuid,
  pParent       uuid default null,
  pType         uuid default null,
  pCode         text default null,
  pLabel        text default null,
  pDescription  text default null,
  pValue        numeric default null,
  pUnit         text default null,
  pMetadata     jsonb default null
) RETURNS       void
AS $$
DECLARE
  uMethod       uuid;
BEGIN
  PERFORM EditDocument(pId, pParent, pType, pLabel, pDescription, pDescription, current_locale());

  UPDATE db.sensor
     SET code = coalesce(pCode, code),
         value = coalesce(pValue, value),
         unit = coalesce(pUnit, unit),
         metadata = CheckNull(coalesce(pMetadata, metadata, jsonb_build_object()))
   WHERE id = pId;

  uMethod := GetMethod(GetObjectClass(pId), GetAction('edit'));
  PERFORM ExecuteMethod(pId, uMethod);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- GetSensor -------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION GetSensor (
  pCode     text
) RETURNS   uuid
AS $$
  SELECT id FROM db.sensor WHERE code = pCode;
$$ LANGUAGE sql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

Key patterns in `Create*`:
1. Validate the type belongs to the correct entity using `GetEntityCode(uClass)`
2. Call the parent's Create function first: `CreateDocument(...)` or `CreateReference(...)`
3. Insert the specialized row into `db.sensor` (with `id = uDocument`)
4. Get the `create` method and execute it: `GetMethod(uClass, GetAction('create'))` then `ExecuteMethod(uDocument, uMethod)`

Key patterns in `Edit*`:
1. Call the parent's Edit function: `EditDocument(...)`
2. Update the specialized columns with `coalesce()` to preserve existing values
3. Get the `edit` method and execute it, optionally passing old/new state as JSON

## Step 5: Write api.sql (API Layer)

The API layer provides the public-facing functions. It follows a strict pattern: one view and 6 functions.

```sql
--------------------------------------------------------------------------------
-- api.sensor ------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE VIEW api.sensor
AS
  SELECT t.* FROM ObjectSensor t INNER JOIN AccessSensor a ON t.id = a.object;

GRANT SELECT ON api.sensor TO administrator;

--------------------------------------------------------------------------------
-- api.add_sensor --------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION api.add_sensor (
  pParent       uuid,
  pType         uuid,
  pCode         text,
  pLabel        text default null,
  pDescription  text default null,
  pValue        numeric default null,
  pUnit         text default null,
  pMetadata     jsonb default null
) RETURNS       uuid
AS $$
BEGIN
  RETURN CreateSensor(pParent, coalesce(pType, GetType('default.sensor')), pCode, pLabel, pDescription, pValue, pUnit, pMetadata);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- api.update_sensor -----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION api.update_sensor (
  pId           uuid,
  pParent       uuid default null,
  pType         uuid default null,
  pCode         text default null,
  pLabel        text default null,
  pDescription  text default null,
  pValue        numeric default null,
  pUnit         text default null,
  pMetadata     jsonb default null
) RETURNS       void
AS $$
BEGIN
  PERFORM FROM db.sensor WHERE id = pId;
  IF NOT FOUND THEN
    PERFORM ObjectNotFound('sensor', 'id', pId);
  END IF;

  PERFORM EditSensor(pId, pParent, pType, pCode, pLabel, pDescription, pValue, pUnit, pMetadata);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- api.set_sensor (upsert) -----------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION api.set_sensor (
  pId           uuid,
  pParent       uuid default null,
  pType         uuid default null,
  pCode         text default null,
  pLabel        text default null,
  pDescription  text default null,
  pValue        numeric default null,
  pUnit         text default null,
  pMetadata     jsonb default null
) RETURNS       SETOF api.sensor
AS $$
BEGIN
  IF pId IS NULL THEN
    pId := api.add_sensor(pParent, pType, pCode, pLabel, pDescription, pValue, pUnit, pMetadata);
  ELSE
    PERFORM api.update_sensor(pId, pParent, pType, pCode, pLabel, pDescription, pValue, pUnit, pMetadata);
  END IF;

  RETURN QUERY SELECT * FROM api.sensor WHERE id = pId;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- api.get_sensor --------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION api.get_sensor (
  pId        uuid
) RETURNS    SETOF api.sensor
AS $$
  SELECT * FROM api.sensor WHERE id = pId
$$ LANGUAGE SQL
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- api.count_sensor ------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION api.count_sensor (
  pSearch   jsonb default null,
  pFilter   jsonb default null
) RETURNS   SETOF bigint
AS $$
BEGIN
  RETURN QUERY EXECUTE api.sql('kernel', 'ObjectSensor', pSearch, pFilter, 0, null, '{}'::jsonb, '["count(id)"]'::jsonb);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- api.list_sensor -------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION api.list_sensor (
  pSearch   jsonb default null,
  pFilter   jsonb default null,
  pLimit    integer default null,
  pOffSet   integer default null,
  pOrderBy  jsonb default null
) RETURNS   SETOF api.sensor
AS $$
BEGIN
  RETURN QUERY EXECUTE api.sql('kernel', 'ObjectSensor', pSearch, pFilter, pLimit, pOffSet, pOrderBy);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

The 6 API functions follow a strict naming convention:
- `api.add_<entity>` -- creates a new record, returns UUID
- `api.update_<entity>` -- updates an existing record, returns void
- `api.set_<entity>` -- upsert (add if id is NULL, update otherwise), returns SETOF api.entity
- `api.get_<entity>` -- returns one record by ID
- `api.count_<entity>` -- returns count with search/filter support
- `api.list_<entity>` -- returns list with search/filter/pagination

### Where row-level access actually happens

Two different paths, and neither of them lives in `ObjectSensor`:

- **By id** (`api.get_sensor`) reads the `api.sensor` view, which carries the
  static `INNER JOIN AccessSensor`. Nothing else is needed -- do **not** add
  `CheckObjectAccess(id, B'100')` to the `WHERE` clause: the join already did it,
  and `CheckObjectAccess` costs one `aou()` call per row.
- **By list** (`api.count_sensor`, `api.list_sensor`) goes through
  `api.sql('kernel', 'ObjectSensor', …)`. When the scheme is `kernel` **and** the
  session is not an administrator, `api.sql()` looks for a view named
  `replace(lower('ObjectSensor'),'object','access')` -- that is, `accesssensor` --
  in schema `kernel`, and appends `INNER JOIN kernel.accesssensor aou ON t.id = aou.object`
  to the generated statement. An administrator gets no join at all: access is
  total by definition, so the check could only cost time.

Passing `'api'` and `'sensor'` instead is the classic mistake. It works, it
returns rows, and it applies **no access filtering whatsoever** -- the scheme is
not `kernel`, so the join is never appended and no error is raised. Verify the
generated statement rather than trusting inspection:

```sql
SELECT api.sql('kernel','ObjectSensor', null, null, 5);
-- administrator → FROM kernel.ObjectSensor t
-- anyone else   → FROM kernel.ObjectSensor t INNER JOIN kernel.accesssensor aou ON t.id = aou.object
```

Lists that are not entity objects -- histories, logs, link tables, dashboards --
have no `Access*` view and stay on `api.sql('api', '<name>', …)`.

Full model, including the migration path for projects still on the older
"`Object{Class}` joins `Access{Class}`" shape: [RLS.md](../RLS.md).

## Step 6: Write rest.sql (REST Dispatcher)

See [75-REST-Endpoint-Guide](75-REST-Endpoint-Guide.md) for the full guide. Here is the standard template:

```sql
--------------------------------------------------------------------------------
-- REST SENSOR -----------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION rest.sensor (
  pPath       text,
  pPayload    jsonb default null
) RETURNS     SETOF json
AS $$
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
  WHEN '/sensor/type' THEN

    FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(fields jsonb)
    LOOP
      FOR e IN EXECUTE format('SELECT %s FROM api.type($1)', JsonbToFields(r.fields, GetColumns('type', 'api'))) USING GetEntity('sensor')
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  WHEN '/sensor/method' THEN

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

  WHEN '/sensor/count' THEN

    IF pPayload IS NOT NULL THEN
      arKeys := array_cat(arKeys, ARRAY['search', 'filter', 'reclimit', 'recoffset', 'orderby']);
      PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);
    ELSE
      pPayload := '{}';
    END IF;

    IF jsonb_typeof(pPayload) = 'array' THEN

      FOR r IN SELECT * FROM jsonb_to_recordset(pPayload) AS x(search jsonb, filter jsonb)
      LOOP
        FOR e IN SELECT * FROM api.count_sensor(r.search, r.filter) AS count
        LOOP
          RETURN NEXT row_to_json(e);
        END LOOP;
      END LOOP;

    ELSE

      FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(search jsonb, filter jsonb)
      LOOP
        FOR e IN SELECT * FROM api.count_sensor(r.search, r.filter) AS count
        LOOP
          RETURN NEXT row_to_json(e);
        END LOOP;
      END LOOP;

    END IF;

  WHEN '/sensor/set' THEN

    IF pPayload IS NULL THEN
      PERFORM JsonIsEmpty();
    END IF;

    arKeys := array_cat(arKeys, GetRoutines('set_sensor', 'api', false));
    PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

    IF jsonb_typeof(pPayload) = 'array' THEN

      FOR r IN EXECUTE format('SELECT row_to_json(api.set_sensor(%s)) FROM jsonb_to_recordset($1) AS x(%s)', array_to_string(GetRoutines('set_sensor', 'api', false, 'x'), ', '), array_to_string(GetRoutines('set_sensor', 'api', true), ', ')) USING pPayload
      LOOP
        RETURN NEXT r;
      END LOOP;

    ELSE

      FOR r IN EXECUTE format('SELECT row_to_json(api.set_sensor(%s)) FROM jsonb_to_record($1) AS x(%s)', array_to_string(GetRoutines('set_sensor', 'api', false, 'x'), ', '), array_to_string(GetRoutines('set_sensor', 'api', true), ', ')) USING pPayload
      LOOP
        RETURN NEXT r;
      END LOOP;

    END IF;

  WHEN '/sensor/get' THEN

    IF pPayload IS NULL THEN
      PERFORM JsonIsEmpty();
    END IF;

    arKeys := array_cat(arKeys, ARRAY['id', 'fields']);
    PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);

    IF jsonb_typeof(pPayload) = 'array' THEN

      FOR r IN SELECT * FROM jsonb_to_recordset(pPayload) AS x(id uuid, fields jsonb)
      LOOP
        FOR e IN EXECUTE format('SELECT %s FROM api.get_sensor($1)', JsonbToFields(r.fields, GetColumns('sensor', 'api'))) USING r.id
        LOOP
          RETURN NEXT row_to_json(e);
        END LOOP;
      END LOOP;

    ELSE

      FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(id uuid, fields jsonb)
      LOOP
        FOR e IN EXECUTE format('SELECT %s FROM api.get_sensor($1)', JsonbToFields(r.fields, GetColumns('sensor', 'api'))) USING r.id
        LOOP
          RETURN NEXT row_to_json(e);
        END LOOP;
      END LOOP;

    END IF;

  WHEN '/sensor/list' THEN

    IF pPayload IS NOT NULL THEN
      arKeys := array_cat(arKeys, ARRAY['fields', 'search', 'filter', 'reclimit', 'recoffset', 'orderby']);
      PERFORM CheckJsonbKeys(pPath, arKeys, pPayload);
    ELSE
      pPayload := '{}';
    END IF;

    FOR r IN SELECT * FROM jsonb_to_record(pPayload) AS x(fields jsonb, search jsonb, filter jsonb, reclimit integer, recoffset integer, orderby jsonb)
    LOOP
      FOR e IN EXECUTE format('SELECT %s FROM api.list_sensor($1, $2, $3, $4, $5)', JsonbToFields(r.fields, GetColumns('sensor', 'api'))) USING r.search, r.filter, r.reclimit, r.recoffset, r.orderby
      LOOP
        RETURN NEXT row_to_json(e);
      END LOOP;
    END LOOP;

  ELSE
    RETURN NEXT ExecuteDynamicMethod(pPath, pPayload);
  END CASE;

  RETURN;
END;
$$ LANGUAGE plpgsql
  SECURITY DEFINER
  SET search_path = kernel, pg_temp;
```

## Step 7: Write event.sql (Event Handlers)

See [76-Event-Handler-Guide](76-Event-Handler-Guide.md) for the full guide. The minimum set is 9 standard events plus the `drop` cleanup:

```sql
--------------------------------------------------------------------------------
-- EventSensorCreate -----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorCreate (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'create', 'Sensor created.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorOpen -------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorOpen (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'open', 'Sensor opened.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorEdit -------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorEdit (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'edit', 'Sensor updated.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorSave -------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorSave (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'save', 'Sensor saved.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorEnable -----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorEnable (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'enable', 'Sensor enabled.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorDisable ----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorDisable (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'disable', 'Sensor disabled.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorDelete -----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorDelete (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'delete', 'Sensor deleted.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorRestore ----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorRestore (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'restore', 'Sensor restored.', pObject);
END;
$$ LANGUAGE plpgsql;

--------------------------------------------------------------------------------
-- EventSensorDrop -------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EventSensorDrop (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
DECLARE
  r         record;
BEGIN
  SELECT label INTO r FROM db.object_text WHERE object = pObject AND locale = current_locale();

  DELETE FROM db.sensor WHERE id = pObject;

  PERFORM WriteToEventLog('W', 2000, 'drop', '[' || pObject || '] [' || coalesce(r.label, '') || '] Sensor destroyed.');
END;
$$ LANGUAGE plpgsql;
```

## Step 8: Write init.sql (Class Registration)

The `init.sql` defines three functions: `Add<Entity>Events`, `Add<Entity>Methods` (or use `AddDefaultMethods`), and `CreateClass<Entity>` + `CreateEntity<Entity>`.

```sql
--------------------------------------------------------------------------------
-- AddSensorEvents -------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION AddSensorEvents (
  pClass        uuid
)
RETURNS         void
AS $$
DECLARE
  r             record;

  uParent       uuid;
  uEvent        uuid;
BEGIN
  uParent := GetEventType('parent');
  uEvent := GetEventType('event');

  FOR r IN SELECT * FROM Action
  LOOP

    IF r.code = 'create' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor created', 'EventSensorCreate();');
    END IF;

    IF r.code = 'open' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor opened', 'EventSensorOpen();');
    END IF;

    IF r.code = 'edit' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor updated', 'EventSensorEdit();');
    END IF;

    IF r.code = 'save' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor saved', 'EventSensorSave();');
    END IF;

    IF r.code = 'enable' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor enabled', 'EventSensorEnable();');
    END IF;

    IF r.code = 'disable' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor disabled', 'EventSensorDisable();');
    END IF;

    IF r.code = 'delete' THEN
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor will be deleted', 'EventSensorDelete();');
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
    END IF;

    IF r.code = 'restore' THEN
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor restored', 'EventSensorRestore();');
    END IF;

    IF r.code = 'drop' THEN
      PERFORM AddEvent(pClass, uEvent, r.id, 'Sensor will be destroyed', 'EventSensorDrop();');
      PERFORM AddEvent(pClass, uParent, r.id, 'Parent class events');
    END IF;

  END LOOP;
END
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- CreateClassSensor -----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION CreateClassSensor (
  pParent       uuid,
  pEntity       uuid
)
RETURNS         uuid
AS $$
DECLARE
  uClass        uuid;
  uType         uuid;
BEGIN
  -- Class
  uClass := AddClass(pParent, pEntity, 'sensor', 'Sensor', false);

  -- Type
  uType := AddType(uClass, 'default.sensor', 'Default', 'Default sensor.');

  -- Events
  PERFORM AddSensorEvents(uClass);

  -- Methods (standard lifecycle)
  PERFORM AddDefaultMethods(uClass);

  RETURN uClass;
END
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- CreateEntitySensor ----------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION CreateEntitySensor (
  pParent       uuid
)
RETURNS         uuid
AS $$
DECLARE
  uEntity       uuid;
BEGIN
  -- Entity
  uEntity := AddEntity('sensor', 'Sensor');

  -- Class
  PERFORM CreateClassSensor(pParent, uEntity);

  -- API route
  PERFORM RegisterRoute('sensor', AddEndpoint('SELECT * FROM rest.sensor($1, $2);'));

  RETURN uEntity;
END
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

Key points:
- `AddEntity` registers the entity name (must be unique system-wide)
- `AddClass` creates the class in the hierarchy: `pParent` is the parent class (e.g., `GetClass('document')`)
- `AddType` creates at least one type for the class (format: `'qualifier.entity'`)
- `AddDefaultMethods` sets up the standard 4-state workflow (created/enabled/disabled/deleted)
- `RegisterRoute` + `AddEndpoint` wires the REST endpoint

## Step 9: Write create.psql and update.psql

### create.psql (includes everything):

```sql
\echo [M] call table.sql
\ir table.sql

\echo [M] call view.sql
\ir view.sql

\echo [M] call routine.sql
\ir routine.sql

\echo [M] call api.sql
\ir api.sql

\echo [M] call rest.sql
\ir rest.sql

\echo [M] call event.sql
\ir event.sql

\echo [M] call init.sql
\ir init.sql
```

### update.psql (excludes table.sql and init.sql):

```sql
\echo [M] call view.sql
\ir view.sql

\echo [M] call routine.sql
\ir routine.sql

\echo [M] call api.sql
\ir api.sql

\echo [M] call rest.sql
\ir rest.sql

\echo [M] call event.sql
\ir event.sql
```

## Step 10: Wire Up to Parent

### Register in parent create.psql

Add to `entity/object/document/create.psql`:
```sql
\ir './sensor/create.psql'
```

Add to `entity/object/document/update.psql`:
```sql
\ir './sensor/update.psql'
```

### Register in InitConfigurationEntity()

Add to `entity/init.sql` inside `InitConfigurationEntity()`:
```sql
  -- Sensor
  PERFORM CreateEntitySensor(uParent);  -- uParent = GetClass('document')
```

## Complete Checklist

- [ ] Created directory `entity/object/document/sensor/`
- [ ] `table.sql` -- table with FK to parent, BEFORE INSERT trigger copying id
- [ ] `view.sql` -- Sensor, AccessSensor, ObjectSensor views
- [ ] `routine.sql` -- CreateSensor, EditSensor, GetSensor
- [ ] `api.sql` -- api.sensor view + add/update/set/get/count/list functions
- [ ] `rest.sql` -- rest.sensor dispatcher with type/method/count/set/get/list routes
- [ ] `event.sql` -- 9 Event* functions (create/open/edit/save/enable/disable/delete/restore/drop)
- [ ] `init.sql` -- AddSensorEvents, CreateClassSensor, CreateEntitySensor
- [ ] `create.psql` -- includes all files
- [ ] `update.psql` -- includes all except table.sql and init.sql
- [ ] Parent `create.psql` / `update.psql` updated with `\ir` to sensor
- [ ] `InitConfigurationEntity()` updated with `CreateEntitySensor(uParent)` call
