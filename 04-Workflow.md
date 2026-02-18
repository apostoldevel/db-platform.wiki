<!-- Wiki page: Section 04 | Source: Документооборот.md -->

# Workflow

**Workflow** is the sequence of actions performed on an object that lead to the occurrence of an event (or cascade of events) capable of affecting the object's state.

- The sequence of transitions from one object state to another is called the **_lifecycle_**.

> As described in the [Architecture](02-Architecture), the unit of data storage in the system is not a row in a table, but an **object**. The concept of a table is replaced by an **entity**.

## Entity

- Characterizes the physical or logical meaning of an _object_.

An **entity** is defined by the system developer and, unlike other object characteristics, cannot be modified by system users.

The platform defines the following entities:

| Code | Name |
|------|------|
| `object` | Object |
| `document` | Document |
| `reference` | Reference |
| `address` | Address |
| `client` | Client |
| `device` | Device |
| `job` | Job |
| `message` | Message |
| `agent` | Agent |
| `calendar` | Calendar |
| `category` | Category |
| `currency` | Currency |
| `measure` | Measure |
| `model` | Model |
| `program` | Program |
| `project` | Project |
| `property` | Property |
| `scheduler` | Scheduler |
| `vendor` | Vendor |
| `version` | Version |

## Class

- A class is a conditional division of objects by certain characteristics within a given entity.

- An object's class characterizes the object itself and, unlike an entity, can be created by system users independently.

- Object classes are organized as a tree, forming a hierarchical structure. Each object class has its own workflow scheme configured -- a list defining which states the object can be in. For each state, a list of available actions is created; for each action, a list of events is created; and a transition table is configured for moving from one state to another -- the **_lifecycle_**.

- An object's class can be **_abstract_**. It is impossible to create an object with an abstract class.

## Class Tree

```
object (abstract)
+-- document (abstract)
|   +-- address
|   +-- client
|   +-- device
|   +-- job
|   +-- message (abstract)
|       +-- inbox
|       +-- outbox
+-- reference (abstract)
    +-- agent
    +-- calendar
    +-- category
    +-- currency
    +-- measure
    +-- model
    +-- program
    +-- project
    +-- property
    +-- scheduler
    +-- vendor
    +-- version
```

Configuration projects extend this tree. For example, a class `station` might be added under `device`, or `subscription` and `payment` under `document`.

## State

- Every object in the system is in one state or another.

- An object's _state_ is bound to the object's class.

The list of states for each object class is individual and can be configured by the user at their own discretion.

### State Types

The system has four fixed state types:

| Code | Name | Description |
|------|------|-------------|
| `created` | Created | Initial state of every new object |
| `enabled` | Enabled | Active/operational state |
| `disabled` | Disabled | Inactive/suspended state |
| `deleted` | Deleted | Soft-deleted state |

### State Machine Diagram

```
        +------- restore --------+
        v                        |
   +---------+  enable   +---------+  disable  +----------+
   | Created |---------->| Enabled |---------->| Disabled |
   |(created)|           |(enabled)|           |(disabled)|
   +----+----+           +----+----+           +----+-----+
        | disable              |  enable            |  enable
        v                      |  ^                 |  ^
   +----------+                |  |                 |  |
   | Disabled |<---------------+  +-----------------+  |
   +----+-----+                                        |
        | delete    delete --+  delete --+             |
        v           v        |  v        |             |
   +---------+              -+          -+             |
   | Deleted |<--------------<----------+              |
   |(deleted)|                                         |
   +----+----+                                         |
        | restore                                      |
        +----------------------------------------------+
```

### Object States

An object state is an intermediate link in the system's workflow chain.

Each state type must correspond to at least one object state, from which it follows that every object can be in at least four states. State types are not available for modification by system users, but based on these types, users can create as many custom object states as needed.

The initial state of any new object in the system is "Created". A defined list of actions is set for each object state. Transition from one object state to another occurs only when a specific action is performed on the object.

## Action

- Actions performed on an object, like object states, are defined for each object class and are drawn from a developer-defined list.

The platform seeds **54 actions**, including: `create`, `enable`, `disable`, `delete`, `restore`, `drop`, `open`, `edit`, `save`, `update`, `send`, `pay`, `approve`, `cancel`, `confirm`, `execute`, `complete`, `done`, `fail`, `start`, `stop`, `submit`, and many more.

Based on these defined actions, by adding new ones or overriding existing ones, the system user can form their own list of **_methods_** and **_events_** for each class.

## Method (Dynamic)

- A method is the visual part of the system's workflow chain.

A method is created and invoked either with or without regard to the object's state. Since the ability to invoke a method changes depending on the object's state, the method acquires a dynamic character.

Methods are displayed in the user interface as buttons and menu items.

### Default Methods

When `AddDefaultMethods(pClass)` is called for a class, the system creates:

**10 global methods** (callable from any state):

| Method | Action | Description |
|--------|--------|-------------|
| `create` | create | Create a new object |
| `open` | open | Open/view the object |
| `edit` | edit | Begin editing |
| `save` | save | Save changes |
| `update` | update | Update the object |
| `enable` | enable | Enable the object |
| `disable` | disable | Disable the object |
| `delete` | delete | Soft-delete the object |
| `restore` | restore | Restore from deleted |
| `drop` | drop | Permanently destroy |

**State-specific methods** with auto-generated codes (format: `"state_code:action_code"`):

| Current State | Method Code | Action | New State |
|---------------|-------------|--------|-----------|
| `created` | `created:enable` | enable | `enabled` |
| `created` | `created:disable` | disable | `disabled` |
| `created` | `created:delete` | delete | `deleted` |
| `enabled` | `enabled:disable` | disable | `disabled` |
| `enabled` | `enabled:delete` | delete | `deleted` |
| `disabled` | `disabled:enable` | enable | `enabled` |
| `disabled` | `disabled:delete` | delete | `deleted` |
| `deleted` | `deleted:restore` | restore | `enabled` |
| `deleted` | `deleted:drop` | drop | _(object destroyed)_ |

### Transition Table

A **transition** maps `(current_state, method) -> new_state`. This is what drives the state machine. When a method is executed, the system looks up the transition for the current state and changes the object's state accordingly.

- Methods without a state binding are "global" -- they can execute from any state.
- Methods with a state binding only execute when the object is in that specific state.

## Event

- An event is the reaction to an action performed on an object, invoked through a method.

PL/pgSQL functions are bound to each object event. When an event occurs, the system kernel sequentially executes the code in the functions bound to the event (invoking an **_event cascade_**). The executed code can be anything and serve any purpose -- whether it is checking the object for a state transition or informing the user about incorrectly filled fields.

**Events** are the key element because the functions bound to events contain the code responsible for the business logic of the project built on this [System](01-System).

### Event Types

| Code | Name | Description |
|------|------|-------------|
| `parent` | Parent | Inherit events from the parent class. The engine walks up the class tree, executing parent events first. |
| `event` | Event | A PL/pgSQL function call. The `text` field contains the function name (e.g., `EventClientCreate`). |
| `plpgsql` | PL/pgSQL | Inline PL/pgSQL code stored directly in the `text` field. |

### Event Cascade Execution

When a method fires, the workflow engine:

1. Looks up all events for the method's action on the object's class.
2. For events of type `parent`, recursively walks up the class hierarchy, executing parent class events first.
3. Executes events in `sequence` order.
4. Each event handler function receives the object context (object ID, class, method, action, params) via session variables.

This cascade mechanism allows child classes to inherit behavior from parent classes while adding or overriding specific logic. For example, when a `station` object is created:
- First, `EventObjectCreate` fires (from the root `object` class)
- Then, `EventDocumentCreate` fires (from `document`)
- Then, `EventDeviceCreate` fires (from `device`)
- Finally, `EventStationCreate` fires (from `station` itself)

## Access Control

The workflow module implements two of the three access control layers:

### ACU -- Class-Level Access (5-bit mask: `{a,c,s,u,d}`)

| Bit | Permission | Description |
|-----|------------|-------------|
| `a` | access | Can see the class exists |
| `c` | create | Can create objects of this class |
| `s` | select | Can read/list objects |
| `u` | update | Can edit objects |
| `d` | delete | Can delete objects |

ACU entries are automatically created when a new class is added:
- **Root class**: administrator = `11111`, apibot = `01110`
- **Document subclass**: + user group = `11000`
- **Reference subclass**: + user group = `10100`
- **Message subclass**: + mailbot = `01110`

Managed via: `chmodc(pClass, pMask, pUserId)` (supports recursive propagation).

### AMU -- Method-Level Access (3-bit mask: `{x,v,e}`)

| Bit | Permission | Description |
|-----|------------|-------------|
| `x` | execute | Can invoke the method |
| `v` | visible | Method appears in the UI |
| `e` | enable | Method is active/clickable |

AMU entries are auto-populated from ACU when a method is created (visible methods get `111`, hidden methods get `101`).

Managed via: `chmodm(pMethod, pMask, pUserId)`.

### AOU -- Object-Level Access

The third layer (AOU) is implemented in the entity/object module and provides per-object permissions. See [Architecture](02-Architecture) for details.

## Workflow Tables

The workflow module defines 20 tables (10 core + 10 internationalization `_text` tables):

| Table | Description |
|-------|-------------|
| `db.entity` | Business entities |
| `db.class_tree` | Class hierarchy (parent, level, abstract flag) |
| `db.type` | Object types per class |
| `db.state_type` | Four fixed state types |
| `db.state` | States per class (bound to state type) |
| `db.action` | Action catalog (54 seeded values) |
| `db.method` | Methods (class + state + action binding) |
| `db.transition` | State transitions (current state + method -> new state) |
| `db.event` | Events per class + action (with sequence and enabled flag) |
| `db.acu` | Class access control (user/group permissions) |
| `db.amu` | Method access control (user/group permissions) |
| `db.event_type` | Event type catalog (parent, event, plpgsql) |
| `db.priority` | Priority levels (low, medium, high, critical) |

Each core table (except `acu`, `amu`, `transition`) has a companion `_text` table providing localized `name`/`label`/`description` per locale.

## Entity Registration Pattern

To register a new entity in the workflow system (done in each entity's `init.sql`):

```sql
-- 1. Create entity
PERFORM AddEntity('myentity', 'My Entity');

-- 2. Create class hierarchy
uClass := AddClass(GetClass('document'), GetEntity('object'), 'myentity', 'My Entity', false);

-- 3. Set up default workflow (states, methods, transitions)
PERFORM AddDefaultMethods(uClass);

-- 4. Add events (link actions to handler functions)
PERFORM AddEvent(uClass, GetEventType('parent'), GetAction('create'), 'EventMyEntityCreate');
PERFORM AddEvent(uClass, GetEventType('parent'), GetAction('edit'), 'EventMyEntityEdit');

-- 5. Add types
PERFORM AddType(uClass, 'default', 'Default');

-- 6. Register REST route
PERFORM RegisterRoute('myentity', 'rest.myentity');
```
