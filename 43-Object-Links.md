<!-- Wiki page: Section 43 | Source: Связанные-объекты.md -->

# Object Links

Objects in the system can be linked to one another. Link data is stored with full change history.

To retrieve historical data, switch the system to archival-date mode via the [Session](Session) API.

## API

### Link

```http request
POST /api/v1/object/link
```
Link two objects together.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
object | UUID |  | **Required**. Object identifier.
linked | UUID |  | **Required**. Linked object identifier.
key | STRING |  | **Optional**. Link key. If omitted, defaults to the linked object identifier.
datefrom | TIMESTAMP |  | **Optional**. Link date and time.

**NOTE**: Omitted keys are treated as `null`.

**NOTE**: The response will contain the data returned by the [Get](#get) action.

### Unlink

```http request
POST /api/v1/object/unlink
```
Remove the link between two objects.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
object | UUID |  | **Required**. Object identifier.
linked | UUID |  | **Required**. Linked object identifier.
key | STRING |  | **Optional**. Link key. If omitted, defaults to the linked object identifier.
datefrom | TIMESTAMP |  | **Optional**. Link date and time.

**NOTE**: Omitted keys are treated as `null`.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
object | UUID | Object identifier.
linked | UUID | Linked object identifier.
key | STRING | Key.
datefrom | TIMESTAMP | Link date and time.
unlink | BOOLEAN | Result of the unlink operation.

## Extended API

```http request
POST /api/v1/object/link/<action>
```

Where `<action>` is one of:
- `count` (_Count_)
- `set` (_Set_ -- _Link_ or _Unlink_)
- `get` (_Get_)
- `list` (_List_)

### Count

```http request
POST /api/v1/object/link/count
```
Returns the number of linked objects, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

### Set

```http request
POST /api/v1/object/link/set
```
Link or unlink objects.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
object | UUID |  | **Required**. Object identifier.
linked | UUID |  | **Variant**. Linked object identifier.
key | STRING |  | **Variant**. Link key. If omitted, defaults to the linked object identifier.
datefrom | TIMESTAMP |  | **Optional**. Link date and time.

**NOTE**: If the `linked` key is not specified or is `null`, the action is treated as _Unlink_ (in this case the `key` value must not be empty); otherwise it is treated as _Link_.

**NOTE**: Omitted keys are treated as `null`.

**NOTE**: The response will contain the data returned by the _Get_ action. If the `linked` key is not specified or is `null`, the response will be an empty JSON object (in this case it is more convenient to use the [Unlink](#unlink) method).

### Get

```http request
POST /api/v1/object/link/get
```
Retrieve linked object data.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Link identifier.
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Link identifier.
object | UUID | Object identifier.
objectlabel | STRING | Object label.
linked | UUID | Linked object identifier.
linkedlabel | STRING | Linked object label.
key | STRING | Key.
validfromdate | TIMESTAMP | Link validity start date.
validtodate | TIMESTAMP | Link validity end date.

### List

```http request
POST /api/v1/object/link/list
```
Retrieve linked object data as a list, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)
