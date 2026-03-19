<!-- Wiki page: Section 74 | New section -->

# Workflow Customization Guide

The Platform provides a full state-machine workflow engine. Every entity can have its own states, methods (actions in specific states), transitions (state changes), and events. This guide covers how to customize the workflow beyond the default 4-state lifecycle.

## Default Workflow Recap

Calling `AddDefaultMethods(pClass)` in an entity's `init.sql` creates:

```
         ┌─────── restore ────────┐
         v                        |
    [Created] --enable--> [Enabled] --disable--> [Disabled]
         |                    |                       |
         |--disable-->  [Disabled]                    |--enable--> [Enabled]
         |                    |                       |
         |--delete-->   [Deleted]  <--delete--   [Deleted] <--delete--
         |                                            |
         └────────────────────────────────────────────┘
```

**Four state types** (fixed, defined by Platform):
- `created` -- initial state after object creation
- `enabled` -- active/operational state
- `disabled` -- suspended/inactive state
- `deleted` -- soft-deleted state

**Ten global methods** (state-independent, created by `DefaultMethods`):
`create`, `open`, `edit`, `save`, `update`, `enable`, `disable`, `delete`, `restore`, `drop`

**State-specific methods** and **transitions** complete the lifecycle.

## When to Customize

Use custom workflows when your entity needs:
- More than one state per state type (e.g., multiple `enabled` sub-states)
- Custom actions beyond the standard set
- Non-standard transitions between states
- Method visibility rules (hidden methods, auto-triggered methods)

## Core Concepts

### State Types vs States

A **state type** is one of the 4 fixed categories. A **state** is a specific named state that belongs to a state type and a class. You can have **multiple states per state type**.

For example, the Station entity has three states within the `enabled` state type:

```
enabled (state type)
  ├── available  (state)
  ├── unavailable (state)
  └── faulted    (state)
```

### Actions

An **action** is a named operation from the Platform's catalog of 54 actions. The full list includes: `create`, `delete`, `disable`, `enable`, `restore`, `drop`, `open`, `edit`, `save`, `update`, `send`, `pay`, `approve`, `heartbeat`, `available`, `unavailable`, `faulted`, `submit`, `confirm`, `reconfirm`, and many more.

You reference actions by code: `GetAction('available')`.

### Methods

A **method** binds an action to a class and (optionally) a state. Methods have:
- `class` -- which class this method belongs to
- `state` -- which state the method is available in (NULL = global, available in any state)
- `action` -- which action this method performs
- `visible` -- whether the method appears in the UI (default: true)
- `sequence` -- display order

### Transitions

A **transition** defines: when in state X and method Y is executed, move to state Z.

## Writing Custom Methods

Instead of `AddDefaultMethods(pClass)`, write your own `Add<Entity>Methods` function. Here is the Station entity from Project Example as a real example:

```sql
CREATE OR REPLACE FUNCTION AddStationMethods (
  pClass        uuid
)
RETURNS void
AS $$
DECLARE
  uState        uuid;
  uMethod       uuid;

  rec_type      record;
  rec_state     record;
  rec_method    record;
BEGIN
  -- Step 1: Create global methods (state-independent)
  PERFORM DefaultMethods(pClass);

  -- Step 2: Create states and state-specific methods
  FOR rec_type IN SELECT * FROM StateType
  LOOP
    CASE rec_type.code
    WHEN 'created' THEN

      uState := AddState(pClass, rec_type.id, rec_type.code, 'Created');

        PERFORM AddMethod(null, pClass, uState, GetAction('enable'), null, 'Enable');
        PERFORM AddMethod(null, pClass, uState, GetAction('delete'), null, 'Delete');

    WHEN 'enabled' THEN

      -- Multiple states within the 'enabled' state type:

      uState := AddState(pClass, rec_type.id, 'available', 'Available');

        PERFORM AddMethod(null, pClass, uState, GetAction('heartbeat'), null, 'Heartbeat', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('available'), null, 'Available', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('unavailable'), null, 'Unavailable', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('faulted'), null, 'Faulted', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('disable'), null, 'Disable');

      uState := AddState(pClass, rec_type.id, 'unavailable', 'Unavailable');

        PERFORM AddMethod(null, pClass, uState, GetAction('heartbeat'), null, 'Heartbeat', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('available'), null, 'Available', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('unavailable'), null, 'Unavailable', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('faulted'), null, 'Faulted', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('disable'), null, 'Disable');

      uState := AddState(pClass, rec_type.id, 'faulted', 'Faulted');

        PERFORM AddMethod(null, pClass, uState, GetAction('heartbeat'), null, 'Heartbeat', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('available'), null, 'Available', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('unavailable'), null, 'Unavailable');
        PERFORM AddMethod(null, pClass, uState, GetAction('faulted'), null, 'Faulted', null, false);
        PERFORM AddMethod(null, pClass, uState, GetAction('disable'), null, 'Disable');

    WHEN 'disabled' THEN

      uState := AddState(pClass, rec_type.id, rec_type.code, 'Disabled');

        PERFORM AddMethod(null, pClass, uState, GetAction('enable'), null, 'Enable');
        PERFORM AddMethod(null, pClass, uState, GetAction('delete'), null, 'Delete');

    WHEN 'deleted' THEN

      uState := AddState(pClass, rec_type.id, rec_type.code, 'Deleted');

        PERFORM AddMethod(null, pClass, uState, GetAction('restore'), null, 'Restore');
        PERFORM AddMethod(null, pClass, uState, GetAction('drop'), null, 'Drop');

    END CASE;
  END LOOP;

  -- Step 3: Create default transitions for global methods
  PERFORM DefaultTransition(pClass);

  -- Step 4: Create custom transitions
  FOR rec_state IN SELECT * FROM State WHERE class = pClass
  LOOP
    CASE rec_state.code
    WHEN 'created' THEN

      FOR rec_method IN SELECT * FROM Method WHERE state = rec_state.id
      LOOP
        IF rec_method.actioncode = 'enable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'unavailable'));
        END IF;

        IF rec_method.actioncode = 'delete' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'deleted'));
        END IF;
      END LOOP;

    WHEN 'available' THEN

      FOR rec_method IN SELECT * FROM Method WHERE state = rec_state.id
      LOOP
        IF rec_method.actioncode = 'unavailable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'unavailable'));
        END IF;

        IF rec_method.actioncode = 'faulted' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'faulted'));
        END IF;

        IF rec_method.actioncode = 'disable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'disabled'));
        END IF;
      END LOOP;

    WHEN 'unavailable' THEN

      FOR rec_method IN SELECT * FROM Method WHERE state = rec_state.id
      LOOP
        IF rec_method.actioncode = 'available' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'available'));
        END IF;

        IF rec_method.actioncode = 'faulted' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'faulted'));
        END IF;

        IF rec_method.actioncode = 'disable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'disabled'));
        END IF;
      END LOOP;

    WHEN 'faulted' THEN

      FOR rec_method IN SELECT * FROM Method WHERE state = rec_state.id
      LOOP
        IF rec_method.actioncode = 'available' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'available'));
        END IF;

        IF rec_method.actioncode = 'unavailable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'unavailable'));
        END IF;

        IF rec_method.actioncode = 'disable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'disabled'));
        END IF;
      END LOOP;

    WHEN 'disabled' THEN

      FOR rec_method IN SELECT * FROM Method WHERE state = rec_state.id
      LOOP
        IF rec_method.actioncode = 'enable' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'unavailable'));
        END IF;

        IF rec_method.actioncode = 'delete' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'deleted'));
        END IF;
      END LOOP;

    WHEN 'deleted' THEN

      FOR rec_method IN SELECT * FROM Method WHERE state = rec_state.id
      LOOP
        IF rec_method.actioncode = 'restore' THEN
          PERFORM AddTransition(rec_state.id, rec_method.id, GetState(pClass, 'created'));
        END IF;
      END LOOP;
    END CASE;
  END LOOP;
END;
$$ LANGUAGE plpgsql
   SECURITY DEFINER
   SET search_path = kernel, pg_temp;
```

This creates the following state machine for Station:

```
                          ┌─── heartbeat (self) ───┐
                          v                        |
[Created] --enable--> [Unavailable] --available--> [Available]
    |                     |    ^                    |    ^
    |--delete-->          |    |--unavailable--     |    |
    |                     |                   |     |    |
    |                     |--faulted-->  [Faulted]  |    |
    |                     |              |    ^     |    |
    |                     |              |    |     |    |
    |                     |--disable-->  |  --faulted--  |
    |                     |              |         |     |
    |                     |              |--available--->|
    |                     |              |--disable-->   |
    v                     v              v              v
[Deleted] <--delete-- [Disabled] <--disable--    <--disable--
    |                     |
    |--restore-->  [Created]
```

## Key API Functions

### AddState

```sql
uState := AddState(pClass, pStateType, pCode, pLabel);
```

- `pClass` -- the class UUID
- `pStateType` -- state type UUID (from `GetStateType('enabled')` or the loop variable)
- `pCode` -- unique state code within the class (e.g., `'available'`)
- `pLabel` -- display label

### AddMethod

```sql
uMethod := AddMethod(pId, pClass, pState, pAction, pCode, pLabel, pSequence, pVisible);
```

- `pId` -- UUID (NULL to auto-generate)
- `pClass` -- class UUID
- `pState` -- state UUID (NULL = global method)
- `pAction` -- action UUID from `GetAction('...')`
- `pCode` -- method code (NULL = auto-generated as `"state:action"`)
- `pLabel` -- display label
- `pSequence` -- display order (NULL = auto)
- `pVisible` -- whether to show in UI (default: true, set to `false` for automated/hidden methods)

### AddTransition

```sql
PERFORM AddTransition(pCurrentState, pMethod, pNewState);
```

- `pCurrentState` -- state UUID the object must be in
- `pMethod` -- method UUID that triggers the transition
- `pNewState` -- state UUID to transition to

### DefaultMethods and DefaultTransition

`DefaultMethods(pClass)` creates 10 global (stateless) methods: create, open, edit, save, update, enable, disable, delete, restore, drop.

`DefaultTransition(pClass)` creates transitions for those global methods. This is separate from state-specific transitions and should always be called.

`AddDefaultMethods(pClass)` is a convenience that calls both plus creates the standard 4 states with their methods and transitions. Use it when you do not need customization.

## Method Visibility

Methods can be visible or hidden:
- **Visible** (`pVisible => true`, default) -- appears in UI, user can trigger manually
- **Hidden** (`pVisible => false`) -- does not appear in UI, only triggered programmatically

Use hidden methods for:
- Automated state changes (heartbeat, status updates from external systems)
- Background processes
- Methods that should not be user-initiated

Example:
```sql
-- Heartbeat is hidden -- triggered by the system, not the user
PERFORM AddMethod(null, pClass, uState, GetAction('heartbeat'), null, 'Heartbeat', null, false);

-- Disable is visible -- user can trigger it
PERFORM AddMethod(null, pClass, uState, GetAction('disable'), null, 'Disable');
```

## Custom Event Handlers for Custom Actions

When you add custom actions (e.g., `available`, `heartbeat`), you also need events and event handlers:

In `AddStationEvents`:
```sql
IF r.code = 'heartbeat' THEN
  PERFORM AddEvent(pClass, uEvent, r.id, 'Station heartbeat', 'EventStationHeartbeat();');
END IF;

IF r.code = 'available' THEN
  PERFORM AddEvent(pClass, uEvent, r.id, 'Station available', 'EventStationAvailable();');
  PERFORM AddEvent(pClass, uEvent, r.id, 'Change state', 'ChangeObjectState();');
END IF;
```

The `ChangeObjectState()` call is important for custom actions that are not part of the standard lifecycle -- it triggers the actual state transition. Standard actions (`enable`, `disable`, `delete`, `restore`) have their state changes handled by the Platform automatically. Custom actions need `ChangeObjectState()` to be registered as an event.

In `event.sql`:
```sql
CREATE OR REPLACE FUNCTION EventStationHeartbeat (
  pObject   uuid default context_object()
) RETURNS   void
AS $$
BEGIN
  PERFORM WriteToEventLog('M', 1000, 'heartbeat', 'Station heartbeat.', pObject);
END;
$$ LANGUAGE plpgsql;
```

## Localized Method Labels

You can add English translations to methods:

```sql
uMethod := AddMethod(null, pClass, uState, GetAction('enable'), null, 'Enable label in Russian');
PERFORM EditMethodText(uMethod, 'Enable', GetLocale('en'));
```

## Client Entity: Custom Actions Example

The Client entity adds `submit`, `confirm`, and `reconfirm` actions within the `enabled` state:

```sql
WHEN 'enabled' THEN

  uState := AddState(pClass, rec_type.id, rec_type.code, 'Enabled');

    PERFORM AddMethod(null, pClass, uState, GetAction('submit'), pVisible => false);
    PERFORM AddMethod(null, pClass, uState, GetAction('confirm'), pVisible => false);
    PERFORM AddMethod(null, pClass, uState, GetAction('reconfirm'));

    PERFORM AddMethod(null, pClass, uState, GetAction('disable'), null, 'Close');
    PERFORM AddMethod(null, pClass, uState, GetAction('delete'));
```

These actions do not cause state transitions -- they execute their event handlers and stay in the same state. No `AddTransition` call is needed for actions that do not change state.

## Design Patterns Summary

| Pattern | When to Use | Example |
|---------|-------------|---------|
| `AddDefaultMethods(pClass)` | Simple CRUD entity with standard lifecycle | Region, Currency |
| Custom methods, 1 state per type | Standard lifecycle with extra actions | Client (submit/confirm in enabled) |
| Custom methods, N states per type | Complex lifecycle with sub-states | Station (available/unavailable/faulted) |
| Hidden methods | Automated/system-triggered actions | Heartbeat, status sync |
| No-transition actions | Actions that execute events without state change | Submit, confirm |
