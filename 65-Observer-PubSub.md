<!-- Wiki page: Section 65 | New section -->

# Observer / Pub-Sub System

The observer module (platform module #23) implements a publisher/subscriber (pub/sub) event system. Publishers emit events; listeners subscribe with filters and parameters. The system supports real-time event delivery via PostgreSQL's `pg_notify`, access-controlled event filtering, and multiple delivery modes including webhooks.

## Core Concepts

### Publishers

A **publisher** is a named event source. The platform defines 6 predefined publishers, each representing a distinct category of events:

| Publisher | Filter Fields | Purpose |
|-----------|--------------|---------|
| `notify` | entity, class, action, method, object | State transition notifications (fired when an object changes state) |
| `notice` | userid, object, category | User alert notifications (fired when a notice is created) |
| `message` | class, type, agent, code, profile, address, subject | Message queue events (fired on message creation) |
| `replication` | source, class, action | Database replication events (fired on data sync) |
| `log` | type, code, category | Event log entries (fired when a log record is created) |
| `geo` | code | Geographic/coordinate updates (fired on location change) |

Publishers are stored in the `db.publisher` table with a text primary key (`code`). New publishers can be added via `CreatePublisher()`.

### Listeners

A **listener** is a subscription that binds a session (or identity) to a publisher with optional filtering criteria. Listeners are stored in the `db.listener` table:

| Column | Type | Purpose |
|--------|------|---------|
| `publisher` | text FK | Which publisher to listen to |
| `session` | varchar FK | The session code that will receive events |
| `identity` | text | A logical identity within the session (for multiplexing) |
| `filter` | jsonb | Criteria to match against event data |
| `params` | jsonb | Delivery configuration (type, hook definition, etc.) |

## Subscribing and Unsubscribing

### Subscribe

```
POST /api/v1/observer/subscribe
```

```json
{
  "publisher": "notify",
  "filter": {
    "entity": "object",
    "class": "client",
    "action": "enable"
  },
  "params": {
    "type": "notify"
  }
}
```

The session is automatically set to the current session if not provided. The `identity` field allows a single session to have multiple independent subscriptions to the same publisher.

### Unsubscribe

```
POST /api/v1/observer/unsubscribe
```

```json
{
  "publisher": "notify"
}
```

### API Functions

| Function | Returns | Purpose |
|----------|---------|---------|
| `api.subscribe_observer(pPublisher, pSession, pIdentity, pFilter, pParams)` | `SETOF api.listener` | Create or update a subscription |
| `api.unsubscribe_observer(pPublisher, pSession, pIdentity)` | `boolean` | Remove a subscription |

Both functions default `pSession` to the current session if NULL.

## Listener Parameter Types

The `params` field controls how events are delivered to the listener. The `type` key determines the delivery mode:

| Type | Behavior | Description |
|------|----------|-------------|
| `notify` | Return raw notification JSON | The listener receives the raw event data as-is |
| `object` | Return full object | The listener receives the complete object (via `api.get_{entitycode}(pObject)`) |
| `mixed` | Return both | The listener receives both the notification data and the full object |
| `hook` | Execute an API call | The system internally calls `api.run(method, path, payload)` with the configured hook parameters |

### Hook Configuration

When `type` is `hook`, the `params` must include a hook definition:

```json
{
  "type": "hook",
  "hook": {
    "method": "POST",
    "path": "/my/webhook/endpoint",
    "payload": {}
  }
}
```

The hook is executed server-side via `api.run()`, allowing event-driven automation without external polling.

## Filter Validation

When a listener subscribes, its filter is validated against the publisher's allowed filter schema. The `CheckListenerFilter(pPublisher, pFilter)` function verifies that:

1. The filter JSON keys are valid for the specified publisher
2. Entity, class, action, and method codes resolve to valid database records
3. The filter values match expected formats

Each publisher has its own set of allowed filter fields (see the publishers table above). For example, a `notify` subscriber can filter by `entity`, `class`, `action`, `method`, and `object`, while a `log` subscriber can filter by `type`, `code`, and `category`.

The `DoCheckListenerFilter(pPublisher, pFilter)` function is an extension point that configuration projects can override to add custom validation logic.

Similarly, `CheckListenerParams(pPublisher, pParams)` validates the delivery parameters, and `DoCheckListenerParams(pPublisher, pParams)` is its extension point.

## Event Processing

When an event occurs (e.g., a state transition triggers a `pg_notify('notify', ...)`), the C++ application layer receives the notification and calls `daemon.observer()` to dispatch it to matching listeners.

### The Dispatch Chain

1. **C++ receives `pg_notify`** from one of the predefined channels (notify, notice, message, replication, log, geo)
2. **`daemon.observer(pPublisher, pSession, pIdentity, pData, pAgent, pHost)`** is called
3. **`EventListener(pPublisher, pSession, pIdentity, pData)`** iterates over all listeners for the publisher
4. **`FilterListener(pPublisher, pSession, pIdentity, pData)`** checks if each listener's filter matches the event data
5. For matching listeners, the event is dispatched according to the listener's `params.type`

### FilterListener

`FilterListener(pPublisher, pSession, pIdentity, pData)` performs the following checks:

1. Retrieves the listener's filter from `db.listener`
2. Compares each filter field against the corresponding field in the event data
3. For `notify` publisher events: also checks `CheckObjectAccess(B'100')` to ensure the user has select permission on the referenced object
4. Calls `DoFilterListener()` (extension point, returns false by default)
5. Returns `true` if the event passes all filter criteria

### EventListener

`EventListener(pPublisher, pSession, pIdentity, pData)` dispatches events to matching listeners:

1. Iterates over all listeners for the publisher
2. For each listener where `FilterListener` returns true:
   - `notify` type: returns the raw event data as JSON
   - `object` type: calls `api.get_{entitycode}(pObject)` to fetch the full object
   - `mixed` type: returns both the event data and the full object
   - `hook` type: calls `api.run(method, path, payload)` with the hook configuration
3. Calls `DoEventListener()` (extension point, returns event data by default)

## InitListen -- Boot Sequence

The `InitListen()` function is called during daemon startup to initialize PostgreSQL `LISTEN` commands for all publishers:

```sql
CREATE OR REPLACE FUNCTION InitListen()
RETURNS void AS $$
DECLARE
  r record;
BEGIN
  FOR r IN SELECT code FROM db.publisher
  LOOP
    EXECUTE format('LISTEN %I', r.code);
  END LOOP;
END;
$$
```

This ensures that the C++ application layer receives `pg_notify` events from all registered publisher channels. The `daemon.init_listen()` function wraps this for the C++ interface.

## Integration with pg_notify

The observer system is built on PostgreSQL's `pg_notify` mechanism. Various platform modules emit notifications that the observer system routes to subscribers:

| Source Module | pg_notify Channel | Trigger/Function | Data |
|---------------|------------------|-----------------|------|
| notification | `notify` | `t_notification_after_insert` | Full notification row as JSON |
| notification | `inbox` | `t_notification_after_insert` | Object UUID (for inbox messages) |
| notification | `outbox` | `t_notification_after_insert` | Object UUID (for outbox messages) |
| notification | `report` | `t_notification_after_insert` | `{session, id}` (for report execution) |
| notice | `notice` | `t_notice_after_insert` | `{id, userid, object, category}` |
| log | `log` | `t_log_after_insert` | `{id, type, code, username, event, category}` |
| http | `http` | `t_request_after_insert` | Request UUID |
| file | `file` | `t_file_notify` | `{session, operation, id, type, name, path, hash}` |
| replication | `replication` | `t_replication_log` | Replication log entry |

The observer module acts as a multiplexer: a single `pg_notify` event on the `notify` channel can be routed to many different listeners, each receiving only the events that match their filter criteria and in the format they requested.

## REST Endpoints

The observer module provides 11 REST routes:

| Path | Purpose |
|------|---------|
| `/observer/subscribe` | Subscribe to a publisher |
| `/observer/unsubscribe` | Unsubscribe from a publisher |
| `/observer/publisher` | Get a publisher by code |
| `/observer/publisher/get` | Get publisher(s) with field projection |
| `/observer/publisher/count` | Count publishers matching filter |
| `/observer/publisher/list` | List publishers with search/filter/pagination |
| `/observer/listener` | Get a listener by key |
| `/observer/listener/set` | Create or update a listener |
| `/observer/listener/get` | Get listener(s) with field projection |
| `/observer/listener/count` | Count listeners matching filter |
| `/observer/listener/list` | List listeners with search/filter/pagination |

## Kernel Functions Reference

### Publisher Management

| Function | Returns | Purpose |
|----------|---------|---------|
| `CreatePublisher(pCode, pName, pDescription)` | `void` | Create a new publisher |
| `EditPublisher(pCode, pName, pDescription)` | `void` | Update an existing publisher |
| `DeletePublisher(pCode)` | `void` | Delete a publisher |

### Listener Management

| Function | Returns | Purpose |
|----------|---------|---------|
| `CreateListener(pPublisher, pSession, pIdentity, pFilter, pParams)` | `void` | Subscribe (insert listener) |
| `EditListener(pPublisher, pSession, pIdentity, pFilter, pParams)` | `boolean` | Update subscription |
| `DeleteListener(pPublisher, pSession, pIdentity)` | `boolean` | Unsubscribe (delete listener) |

### Validation

| Function | Returns | Purpose |
|----------|---------|---------|
| `CheckListenerFilter(pPublisher, pFilter)` | `void` | Validate filter JSON against publisher schema |
| `DoCheckListenerFilter(pPublisher, pFilter)` | `void` | Extension point for custom filter validation |
| `CheckListenerParams(pPublisher, pParams)` | `void` | Validate delivery params (type, hook structure) |
| `DoCheckListenerParams(pPublisher, pParams)` | `void` | Extension point for custom param validation |

### Event Processing

| Function | Returns | Purpose |
|----------|---------|---------|
| `FilterListener(pPublisher, pSession, pIdentity, pData)` | `boolean` | Test if a listener matches event data (includes access control) |
| `DoFilterListener(pPublisher, pSession, pIdentity, pData)` | `boolean` | Extension point (returns false) |
| `EventListener(pPublisher, pSession, pIdentity, pData)` | `SETOF json` | Dispatch event to matching listeners |
| `DoEventListener(pPublisher, pSession, pIdentity, pData)` | `SETOF json` | Extension point (returns event data) |

### Initialization

| Function | Returns | Purpose |
|----------|---------|---------|
| `InitListen()` | `void` | Execute `LISTEN` for all publishers |
