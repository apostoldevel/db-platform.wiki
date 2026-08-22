<!-- Wiki page: Section 73 | New section -->

# Creating a Reference Entity

This tutorial covers the specifics of creating an entity that extends the `reference` class. References are lookup/catalog data -- simpler than Documents, with no area-based access control, no priority, and typically seeded during database initialization.

## When to Use a Reference

Use a Reference entity when the data:
- Is shared across all tenants/areas (global catalog data)
- Has a unique code within a scope
- Has a localized name and description
- Changes infrequently (lookup tables, catalogs)
- Does not need complex lifecycle management

Examples from Project Example: Region, Currency, Country, Category, Format, Navigation, Model, Measure, Service.

## Table Pattern for References

A Reference entity's table has a FK to `db.reference(id)` with `ON DELETE CASCADE`:

```sql
CREATE TABLE db.region (
    id              uuid PRIMARY KEY,
    reference       uuid NOT NULL REFERENCES db.reference(id) ON DELETE CASCADE
);

COMMENT ON TABLE db.region IS 'Region.';

COMMENT ON COLUMN db.region.id IS 'Identifier.';
COMMENT ON COLUMN db.region.reference IS 'Reference.';

CREATE INDEX ON db.region (reference);
```

The BEFORE INSERT trigger copies the reference ID to the entity ID:

```sql
CREATE OR REPLACE FUNCTION db.ft_region_insert()
RETURNS trigger AS $$
BEGIN
  IF NEW.id IS NULL THEN
    SELECT NEW.reference INTO NEW.id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

CREATE TRIGGER t_region_insert
  BEFORE INSERT ON db.region
  FOR EACH ROW
  EXECUTE PROCEDURE db.ft_region_insert();
```

This ensures `db.region.id = db.reference.id = db.object.id`.

### Minimal vs Extended Tables

The Region entity above is the minimal pattern -- just `id` and `reference`. All the common data (code, name, description) is stored in the parent `db.reference` and `db.reference_text` tables.

If your entity needs additional domain-specific columns, add them to the table:

```sql
CREATE TABLE db.color (
    id              uuid PRIMARY KEY,
    reference       uuid NOT NULL REFERENCES db.reference(id) ON DELETE CASCADE,
    hex_value       text NOT NULL,
    rgb_red         integer,
    rgb_green       integer,
    rgb_blue        integer
);
```

## CreateReference -- The Parent Factory

When creating a Reference entity, you call `CreateReference()` first:

```sql
uReference := CreateReference(pParent, pType, pCode, pName, pDescription);
```

Parameters:
- `pParent` -- parent object UUID (usually NULL for top-level references)
- `pType` -- the type UUID
- `pCode` -- unique code within scope (e.g., `'55'` for Omsk region)
- `pName` -- display name (stored in `db.reference_text` as localized)
- `pDescription` -- description (stored in `db.reference_text` as localized)

`CreateReference` internally:
1. Calls `CreateObject()` which inserts into `db.object`
2. Inserts into `db.reference` with code, scope
3. Inserts into `db.reference_text` with localized name/description
4. Returns the object UUID

## Complete Routine.sql Example (from Project Example Region)

```sql
--------------------------------------------------------------------------------
-- CreateRegion ----------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION CreateRegion (
  pParent       uuid,
  pType         uuid,
  pCode         text,
  pName         text,
  pDescription  text default null
) RETURNS       uuid
AS $$
DECLARE
  uReference    uuid;
  uClass        uuid;
  uMethod       uuid;
BEGIN
  SELECT class INTO uClass FROM db.type WHERE id = pType;

  IF GetClassCode(uClass) <> 'region' THEN
    PERFORM IncorrectClassType();
  END IF;

  uReference := CreateReference(pParent, pType, pCode, pName, pDescription);

  INSERT INTO db.region (id, reference)
  VALUES (uReference, uReference);

  uMethod := GetMethod(uClass, GetAction('create'));
  PERFORM ExecuteMethod(uReference, uMethod);

  RETURN uReference;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- EditRegion ------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION EditRegion (
  pId           uuid,
  pParent       uuid default null,
  pType         uuid default null,
  pCode         text default null,
  pName         text default null,
  pDescription  text default null
) RETURNS       void
AS $$
DECLARE
  uClass        uuid;
  uMethod       uuid;
BEGIN
  PERFORM EditReference(pId, pParent, pType, pCode, pName, pDescription, current_locale());

  SELECT class INTO uClass FROM db.object WHERE id = pId;

  uMethod := GetMethod(uClass, GetAction('edit'));
  PERFORM ExecuteMethod(pId, uMethod);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;

--------------------------------------------------------------------------------
-- GetRegion -------------------------------------------------------------------
--------------------------------------------------------------------------------

CREATE OR REPLACE FUNCTION GetRegion (
  pCode     text
) RETURNS   uuid
AS $$
BEGIN
  RETURN GetReference(pCode, 'region');
END;
$$ LANGUAGE plpgsql
   STABLE STRICT
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

Key differences from Document entities:
- `CreateReference(pParent, pType, pCode, pName, pDescription)` instead of `CreateDocument(pParent, pType, pLabel, pDescription)`
- `EditReference(pId, pParent, pType, pCode, pName, pDescription, current_locale())` instead of `EditDocument(...)`
- The `Get*` function uses `GetReference(pCode, 'entity_name')` -- a Platform helper that looks up by code within entity scope

## View Pattern for References

The three views follow the same pattern as Documents but with key differences:

### View 1: `Region` (Basic)

```sql
CREATE OR REPLACE VIEW Region (Id, Reference,
  Type, TypeCode, TypeName, TypeDescription,
  Code, Name, Label, Description,
  Scope, ScopeCode, ScopeName, ScopeDescription
) AS
  SELECT t.id, t.reference,
         o.type, y.code, ty.name, ty.description,
         r.code, rt.name, ot.label, rt.description,
         r.scope, sc.code, sc.name, sc.description
    FROM db.region t INNER JOIN db.reference         r ON t.reference = r.id AND r.scope = current_scope()
                      LEFT JOIN db.reference_text   rt ON rt.reference = r.id AND rt.locale = current_locale()

                     INNER JOIN db.object            o ON t.reference = o.id
                      LEFT JOIN db.object_text      ot ON ot.object = o.id AND ot.locale = current_locale()

                     INNER JOIN db.type              y ON o.type = y.id
                      LEFT JOIN db.type_text        ty ON ty.type = y.id AND ty.locale = current_locale()

                     INNER JOIN db.scope            sc ON o.scope = sc.id;

GRANT SELECT ON Region TO administrator;
```

Key differences from Document view:
- Joins `db.reference` instead of `db.document`
- Filters by `r.scope = current_scope()` (scope-based instead of area-based)
- Includes `Code`, `Name` from `db.reference` / `db.reference_text`
- No `Area` columns

### View 2: `AccessRegion` (same pattern as Document)

```sql
CREATE OR REPLACE VIEW AccessRegion
AS
WITH _membergroup AS (
  SELECT current_userid() AS userid UNION SELECT userid FROM db.member_group WHERE member = current_userid()
) SELECT object
    FROM db.aou t INNER JOIN _membergroup m ON t.userid = m.userid
   WHERE t.entity = GetEntity('region')
   GROUP BY object
  HAVING (bit_or(t.allow) & ~bit_or(t.deny)) & B'100' = B'100';

GRANT SELECT ON AccessRegion TO administrator;
```

Identical in shape to the Document case -- see
[71-Creating-Entity](71-Creating-Entity.md#view-2-accesssensor----access-filtered-list-of-ids)
for why the mask is aggregated with `bit_or` and tested bitwise rather than
compared. The view is **not** joined into `ObjectRegion`; `api.region` carries a
static join for reads by id, and `api.count_region` / `api.list_region` go
through `api.sql('kernel', 'ObjectRegion', …)`, which appends the join at runtime
for everyone except administrators.

The scope boundary for references lives in `ObjectRegion`, not here: that view
joins `db.reference r … AND r.scope = current_scope()`. Access and scope are two
independent gates.

### View 3: `ObjectRegion` (Full metadata)

```sql
CREATE OR REPLACE VIEW ObjectRegion (Id, Object, Parent,
  Event, EventCode, EventName,
  Class, ClassCode, ClassLabel,
  Type, TypeCode, TypeName, TypeDescription,
  Code, Name, Label, Description,
  StateType, StateTypeCode, StateTypeName,
  State, StateCode, StateLabel, LastUpdate,
  Owner, OwnerCode, OwnerName, Created,
  Oper, OperCode, OperName, OperDate,
  Scope, ScopeCode, ScopeName, ScopeDescription
)
AS
  SELECT t.id, r.object, o.parent,
         o.entity, e.code, et.name,
         o.class, c.code, ct.label,
         o.type, y.code, ty.name, ty.description,
         r.code, rt.name, ot.label, rt.description,
         o.state_type, st.code, stt.name,
         o.state, s.code, sst.label, o.udate,
         o.owner, w.username, w.name, o.pdate,
         o.oper, u.username, u.name, o.ldate,
         o.scope, sc.code, sc.name, sc.description
    FROM db.region t INNER JOIN db.reference         r ON t.reference = r.id AND r.scope = current_scope()
                      LEFT JOIN db.reference_text   rt ON rt.reference = r.id AND rt.locale = current_locale()

                     INNER JOIN db.object            o ON t.reference = o.id
                      LEFT JOIN db.object_text      ot ON ot.object = o.id AND ot.locale = current_locale()

                     INNER JOIN db.entity            e ON o.entity = e.id
                      LEFT JOIN db.entity_text      et ON et.entity = e.id AND et.locale = current_locale()

                     INNER JOIN db.class_tree        c ON o.class = c.id
                      LEFT JOIN db.class_text       ct ON ct.class = c.id AND ct.locale = current_locale()

                     INNER JOIN db.type              y ON o.type = y.id
                      LEFT JOIN db.type_text        ty ON ty.type = y.id AND ty.locale = current_locale()

                     INNER JOIN db.state_type       st ON o.state_type = st.id
                      LEFT JOIN db.state_type_text stt ON stt.type = st.id AND stt.locale = current_locale()

                     INNER JOIN db.state             s ON o.state = s.id
                      LEFT JOIN db.state_text      sst ON sst.state = s.id AND sst.locale = current_locale()

                     INNER JOIN db.user              w ON o.owner = w.id
                     INNER JOIN db.user              u ON o.oper = u.id
                     INNER JOIN db.scope            sc ON o.scope = sc.id;

GRANT SELECT ON ObjectRegion TO administrator;
```

Note: the ObjectView for References has `Scope` but **no** `Area` columns (no `DocumentAreaTree` join).

## Init.sql for Reference Entities

Reference entities can use `AddDefaultMethods(uClass)` for the standard workflow, which is simpler than writing custom methods:

```sql
CREATE OR REPLACE FUNCTION CreateClassRegion (
  pParent       uuid,
  pEntity       uuid
)
RETURNS         uuid
AS $$
DECLARE
  uType         uuid;
  uClass        uuid;
BEGIN
  -- Class
  uClass := AddClass(pParent, pEntity, 'region', 'Region', false);

  -- Type
  uType := AddType(uClass, 'code.region', 'Region codes', 'Region codes.');

  -- Events
  PERFORM AddRegionEvents(uClass);

  -- Methods (standard lifecycle)
  PERFORM AddDefaultMethods(uClass);

  RETURN uClass;
END
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

The `CreateEntity*` function creates the entity and registers the route:

```sql
CREATE OR REPLACE FUNCTION CreateEntityRegion (
  pParent       uuid
)
RETURNS         uuid
AS $$
DECLARE
  uEntity       uuid;
BEGIN
  -- Entity
  uEntity := AddEntity('region', 'Region');

  -- Class
  PERFORM CreateClassRegion(pParent, uEntity);

  -- API route
  PERFORM RegisterRoute('region', AddEndpoint('SELECT * FROM rest.region($1, $2);'));

  RETURN uEntity;
END
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

## Seeding Reference Data

Reference data is typically seeded in a dedicated `Init*` function called from `InitConfiguration()`. Here is the pattern from Project Example:

```sql
CREATE OR REPLACE FUNCTION InitRegion()
RETURNS void
AS $$
DECLARE
  uType uuid;
BEGIN
  uType := GetType('code.region');

  PERFORM CreateRegion(null, uType, '01', 'Republic of Adygea', 'Republic of Adygea');
  PERFORM CreateRegion(null, uType, '02', 'Republic of Bashkortostan', 'Republic of Bashkortostan');
  PERFORM CreateRegion(null, uType, '55', 'Omsk Oblast', 'Omsk Oblast');
  PERFORM CreateRegion(null, uType, '77', 'Moscow', 'City of Moscow');
  -- ... more regions ...
END
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

Then in `InitConfiguration()`:

```sql
PERFORM InitRegion();
```

To enable specific reference items after seeding:

```sql
PERFORM DoEnable(id) FROM api.region WHERE code IN ('55', '77');
```

## API Pattern for References

The API functions are simpler than Documents because there are fewer parameters:

```sql
CREATE OR REPLACE FUNCTION api.add_region (
  pParent       uuid,
  pType         uuid,
  pCode         text,
  pName         text,
  pDescription  text default null
) RETURNS       uuid
AS $$
BEGIN
  RETURN CreateRegion(pParent, coalesce(pType, GetType('code.region')), pCode, pName, pDescription);
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

The `api.set_*`, `api.get_*`, `api.count_*`, and `api.list_*` functions follow the same pattern as Document entities.

## EventDrop for References

The `EventDrop` handler must delete the specialized row before the parent cascade:

```sql
CREATE OR REPLACE FUNCTION EventRegionDrop (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
DECLARE
  r         record;
BEGIN
  SELECT label INTO r FROM db.object_text WHERE object = pObject AND locale = current_locale();

  DELETE FROM db.region WHERE id = pObject;

  PERFORM WriteToEventLog('M', 2000, 'drop', '[' || pObject || '] [' || coalesce(r.label, '') || '] Region destroyed.');
END;
$$ LANGUAGE plpgsql;
```

## Complete Reference Entity Checklist

- [ ] `table.sql` -- `db.myref` with FK to `db.reference(id) ON DELETE CASCADE`, BEFORE INSERT trigger
- [ ] `view.sql` -- `MyRef`, `AccessMyRef`, `ObjectMyRef` (scope-based, no area)
- [ ] `routine.sql` -- `CreateMyRef` (calls `CreateReference`), `EditMyRef` (calls `EditReference`), `GetMyRef`
- [ ] `api.sql` -- `api.myref` view, `api.add_myref`, `api.update_myref`, `api.set_myref`, `api.get_myref`, `api.count_myref`, `api.list_myref`
- [ ] `rest.sql` -- `rest.myref` dispatcher
- [ ] `event.sql` -- 9 standard events (create/open/edit/save/enable/disable/delete/restore/drop)
- [ ] `init.sql` -- `AddMyRefEvents`, `CreateClassMyRef`, `CreateEntityMyRef`, optionally `InitMyRef` for seed data
- [ ] `create.psql` / `update.psql` -- wiring files
- [ ] Registered in `InitConfigurationEntity()` under `GetClass('reference')`
