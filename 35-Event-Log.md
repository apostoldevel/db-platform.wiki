<!-- Wiki page: Section 35 | Source: Журнал-событий.md -->

# Event Log

The event log (`db.log`) records system events for auditing, diagnostics, and operations monitoring.

Events are structured around **three filtering axes**: **scope** (subsystem), **code** (event type), and **category** (entity class).

## Event Types

| Code | Name | Description |
|------|------|-------------|
| M | Message | Informational — normal operations, state transitions. |
| W | Warning | Attention needed — failures, drops, aborts, offline. |
| E | Error | Something broke — exceptions, API errors. |
| D | Debug | Diagnostic detail — exception context, SQL debug. |

## Event Structure

Every event has six key fields:

| Field | Purpose | Example |
|-------|---------|---------|
| `type` | Severity (M/W/E/D) | `'M'` |
| `code` | Numeric event code from registry | `1001` |
| `scope` | Subsystem (two-level via dot) | `'lifecycle'`, `'payment.stripe'` |
| `event` | Detail within scope | `'create'`, `'error'` |
| `text` | Human-readable description | `'Charge point "CP001" created.'` |
| `object` | Related business object UUID | Auto-resolves `category` from class |

### Writing Events

```sql
-- Primary 6-argument signature
PERFORM WriteToEventLog('M', 1001, 'lifecycle', 'create', 'Object created.', pObject);
--                       type code   scope       event     text               object
```

Legacy signatures (without scope) are supported for backward compatibility:

```sql
-- 5-arg (scope = NULL)
PERFORM WriteToEventLog('M', 1001, 'create', 'Object created.', pObject);

-- 4-arg (scope = NULL, event = 'log')
PERFORM WriteToEventLog('M', 1001, 'Object created.', pObject);
```

### Writing Diagnostics (Exception Handlers)

```sql
EXCEPTION WHEN others THEN
  GET STACKED DIAGNOSTICS vMessage = MESSAGE_TEXT, vContext = PG_EXCEPTION_CONTEXT;
  PERFORM WriteDiagnostics(vMessage, vContext, 'payment.stripe', pObject);
  --                       error    stack     scope             object
```

This writes two log entries: an Error with the parsed message and a Debug with the call stack.

## Scope Taxonomy

Hierarchical via dot notation. First level = subsystem, second = detail.

| Scope | Description |
|-------|-------------|
| `lifecycle` | CRUD operations: create, open, edit, save |
| `workflow` | State transitions: enable, disable, delete, restore, drop, cancel |
| `workflow.job` | Job entity: execute, complete, done, fail, abort |
| `workflow.outbox` | Outbox entity: submit, send, done, fail, repeat |
| `workflow.report` | Report entity: execute, complete, fail, abort |
| `notification.email` | Email notifications |
| `notification.push` | Push notifications |
| `notification.sms` | SMS notifications |
| `auth` | Authentication: login, logout, password |
| `admin` | Admin operations: registration warnings |
| `observer` | Observer pub/sub listener events |
| `replication` | Replication diagnostics |
| `debug` | SQL debug logging |
| `exception` | Generic exception handlers |
| `integration` | External integrations, webhooks |

Configuration modules add project-specific scopes (e.g. `payment.stripe`, `ocpp.status`, `charging`).

## Code Registry

### 1xxx — Lifecycle (CRUD)

| Code | Event | Description |
|------|-------|-------------|
| 1001 | create | Object created |
| 1002 | open | Object opened |
| 1003 | edit | Object updated |
| 1004 | save | Object saved |

### 2xxx — Workflow

| Code | Event | Type | Description |
|------|-------|------|-------------|
| 2001 | enable | M | Activated |
| 2002 | disable | M | Deactivated |
| 2003 | delete | M | Soft-deleted |
| 2004 | restore | M | Restored |
| 2005 | drop | W | Permanently destroyed |
| 2010 | submit / execute | M | Submitted or started |
| 2011 | complete | M | Completed |
| 2012 | confirm / done | M | Confirmed or finished |
| 2013 | reconfirm | M | Re-confirmed |
| 2020 | cancel | M | Cancelled |
| 2021 | fail | W | Failed |
| 2022 | close | M | Closed |
| 2023 | return | M | Returned |
| 2025 | abort | W | Aborted |
| 2030 | send | M | Sending (outbox) |
| 2031 | repeat | M | Resending (outbox) |

### 5xxx — Notifications

| Code | Event | Description |
|------|-------|-------------|
| 5001 | send / confirm | Email sent or confirmed |
| 5002 | send | Push notification sent |
| 5003 | send | SMS sent |
| 5010 | listen | Observer listener started |

### 6xxx — Admin & Auth

| Code | Event | Description |
|------|-------|-------------|
| 6001 | phone_mismatch | Different phone registration attempt |
| 6002 | phone_abuse | Registration limit exceeded |
| 6010 | login | User logged in |
| 6011 | logout | User logged out |
| 6012 | password | Password changed (type W) |

### 9xxx — Errors & Diagnostics

| Code | Event | Description |
|------|-------|-------------|
| 9001 | error / context | Exception: error message (E) + call stack (D) |
| 9010 | sql | SQL debug statement (D) |
| 9020 | diagnostic | Replication diagnostic (D) |

Codes 3xxx (business events) and 4xxx (integration) are defined by configuration modules (project-specific).

## API

### Query Event Log

```http request
POST /api/v1/event/log
```

**Request parameters:**

| Name | Type | Description |
|------|------|-------------|
| type | CHAR | **Optional.** Event type: M, W, E, D. |
| code | INTEGER | **Optional.** Event code. |
| scope | STRING | **Optional.** Event scope filter. |
| datefrom | TIMESTAMP | **Optional.** Period start date. |
| dateto | TIMESTAMP | **Optional.** Period end date. |

### Write Event

```http request
POST /api/v1/event/log/set
```

| Name | Type | Description |
|------|------|-------------|
| type | CHAR | **Optional.** Event type (default: M). |
| code | INTEGER | **Optional.** Event code (default: 9999). |
| scope | STRING | **Optional.** Event scope. |
| text | STRING | **Required.** Event description. |

### Get Single Event

```http request
POST /api/v1/event/log/get
```

| Name | Type | Description |
|------|------|-------------|
| id | NUMERIC | **Required.** Entry identifier. |
| fields | JSON array | **Optional.** Field names to return. |

### List Events

```http request
POST /api/v1/event/log/list
```

**Request parameters:** [Common list query parameters](13-Query-Parameters)

### Count Events

```http request
POST /api/v1/event/log/count
```

**Request parameters:** Same search/filter as list.

## Three-Axis Query Examples

```sql
-- All errors from a specific subsystem
SELECT * FROM EventLog WHERE type = 'E' AND scope = 'payment.stripe';

-- Workflow transitions for a specific entity class
SELECT * FROM EventLog WHERE scope = 'workflow' AND category = 'charge_point';

-- Full history of a specific object
SELECT * FROM EventLog WHERE object = '<uuid>' ORDER BY datetime;

-- Auth audit trail
SELECT datetime, username, event, text FROM EventLog
WHERE scope = 'auth' ORDER BY datetime DESC;
```

## Real-Time Monitoring

Every insert fires `pg_notify('log', ...)` with a JSON payload:

```json
{"id": 12345, "type": "E", "code": 9001, "username": "daemon", "scope": "exception", "event": "error", "category": "payment"}
```

Subscribe in C++ or via `LISTEN log` in psql for real-time log streaming.

## Related

- [Notification](38-Notification) — Real-time change notifications
- [Notice](36-Notice) — User-targeted notices
- [Observer (Pub/Sub)](65-Observer-PubSub) — Publisher/listener event system
