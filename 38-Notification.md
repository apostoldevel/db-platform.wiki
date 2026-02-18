<!-- Wiki page: Section 38 | Source: Уведомления.md -->

# Notification

The system implements a notification mechanism for tracking [events](Workflow) that occur within the system.

Every action applied to an object is recorded by the system, and a notification is created. The purpose of these notifications is to inform the client application about changes to the status or data of an object. This allows the client application to track and synchronize changes occurring in the system on a per-object basis, without having to refresh the entire list.

Client applications can receive notifications either **in real time** or **on demand**.

To receive notifications in real time, connect to the system via WebSocket and subscribe to the `notify` publisher. See the [WebSocket API documentation](https://github.com/apostoldevel/module-WebSocketAPI#websocket-api) for details.

For client applications operating in offline mode, notifications can be requested via the REST API. A **checkpoint** parameter must be provided as an integer. The checkpoint is a [UNIX timestamp](https://en.wikipedia.org/wiki/Unix_time) representing the moment from which the list of notifications should be retrieved.

The `/notification/list` request supports an extended format that allows grouping notifications (see examples below), making it possible to obtain a list of object identifiers that require updating.

## API

```http request
POST /api/v1/notification
```
Returns notifications.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
point | INTEGER | UNIX timestamp | **Required**. Checkpoint. Typically this is the time of the last data request or the time when the client went offline.
fields | JSON array |  | **Optional**. A JSON array of field names to return. If not specified, the query returns all fields.

_The response format is described below._

### Get

```http request
POST /api/v1/notification/get
```
Retrieve a notification.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Notification identifier.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Notification identifier.
datetime | TIMESTAMP | Date and time.
userid | UUID | User account identifier.
object | UUID | Object identifier.
entity | UUID | Entity identifier.
entitycode | STRING | Entity code.
class | UUID | Class identifier.
classcode | STRING | Class code.
action | UUID | Action identifier.
actioncode | STRING | Action code.
method | UUID | Method identifier.
methodcode | STRING | Method code.

### Count

```http request
POST /api/v1/notification/count
```
Returns the number of notifications, with optional data filtering.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

### List

```http request
POST /api/v1/notification/list
```
Returns notifications as a list.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

### Changed Objects

```http request
POST /api/v1/notification/changed/objects
```
Retrieve a list of changed objects.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
objects | JSON | array | **Required**. Array of object identifiers.
fromdate | TIMESTAMP | | **Optional**. Start date for the change period.
todate | TIMESTAMP | | **Optional**. End date for the change period.

**Response format:**
Each entity has its own data format, identical to the response from the corresponding `/get` request.

## Examples

### Example 1: Get notifications since a checkpoint

Retrieve all notifications that occurred after the specified UNIX timestamp:

```http request
POST /api/v1/notification HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"point": 1615042858}
```

### Example 2: Filter notifications by class and date

Retrieve notifications for the "calendar" class starting from a specific date:

```http request
POST /api/v1/notification/list HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"search": [{"field": "datetime", "compare": "GEQ", "value": "2021-01-01"}, {"field": "classcode", "value": "calendar"}]}
```

### Example 3: Group changed objects by class

Retrieve object identifiers grouped by class for which changes occurred since a specific date. This is useful for determining which objects need to be refreshed in the client application:

```http request
POST /api/v1/notification/list HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"groupby": ["object", "classcode"], "fields": ["classcode", "object", "count(id)"], "search": [{"field": "datetime", "compare": "GEQ", "value": "2021-01-01"}]}
```

### Example 4: Check for changes on specific objects within a date range

Verify whether changes occurred for a given set of objects during a specified period. This is useful for selective synchronization:

```http request
POST /api/v1/notification/list HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"groupby": ["object"], "fields": ["object", "count(id)"], "search": [{"field": "object", "valarr": ["a32c3316-86f4-406e-841b-87470513c3fa", "5e62baf2-1800-4289-8c27-53554332c0bd"], "compare": "IN"}, {"field": "datetime", "compare": "GEQ", "value": "2021-02-01T00:00:00"}, {"field": "datetime", "compare": "LSS", "value": "2021-03-01T00:00:00"}]}
```

### Example 5: Get changed objects by identifiers

Retrieve full object data for specific changed objects since a given date:

```http request
POST /api/v1/notification/changed/objects HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"objects": ["fe3a69bf-cb80-4fbb-825c-1da3e715b064", "0052033f-fa07-49db-889f-c22d978c7b1d"], "fromdate": "2021-01-01"}
```

## Synchronization Strategy

A typical synchronization flow for an offline-capable client:

1. On startup, call `POST /api/v1/notification` with the last known checkpoint (`point`).
2. Parse the returned notifications to identify which objects have changed.
3. Use `POST /api/v1/notification/changed/objects` to fetch the updated data for those objects.
4. Store the current UNIX timestamp as the new checkpoint for future requests.

## Related

- [Notice](Notice) -- user-targeted notices
- [Event Log](Event-Log) -- system event log
- [List Query Parameters](List-Query-Parameters) -- filtering, sorting, pagination
