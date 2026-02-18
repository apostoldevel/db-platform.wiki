<!-- Wiki page: Section 35 | Source: Журнал-событий.md -->

# Event Log

The event log records system events for auditing and diagnostics purposes.

## Event Types

| Code | Name | Description |
|------|------|-------------|
| M | Message | Informational message. |
| W | Warning | Warning -- something that may require attention. |
| E | Error | Error -- something that failed or needs immediate attention. |

## API

```http request
POST /api/v1/event/log
```
Returns the event log.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
type | CHAR | M, W, E | **Optional**. Event type.
code | INTEGER |  | **Optional**. Event code.
datefrom | TIMESTAMP |  | **Optional**. Period start date.
dateto | TIMESTAMP |  | **Optional**. Period end date.

### Set

```http request
POST /api/v1/event/log/set
```
Adds an entry to the event log.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
type | CHAR | M, W, E | **Optional**. Event type.
code | INTEGER |  | **Optional**. Event code.
text | STRING |  | **Optional**. Event text.

### Get

```http request
POST /api/v1/event/log/get
```
Returns a single event log entry.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | NUMERIC |  | **Required**. Entry identifier.
fields | JSON array |  | **Optional**. A JSON array of field names to return. If not specified, the query returns all fields.

### List

```http request
POST /api/v1/event/log/list
```
Returns event log entries as a list.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

## Related

- [Notification](Notification) -- system notifications about object changes
- [Notice](Notice) -- user-targeted notices
