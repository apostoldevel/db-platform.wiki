<!-- Wiki page: Section 40 | Source: Конечные-точки-документооборота.md -->

# Workflow Endpoints

Core endpoints for interacting with the workflow (document management) subsystem.

## API

## Entity

```http request
POST /api/v1/entity
```
Retrieve the list of entities.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

## Class

```http request
POST /api/v1/class
```
Retrieve the list (tree) of object classes.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

## Action

```http request
POST /api/v1/action
```
Retrieve the list of actions.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

### Execute Action

```http request
POST /api/v1/action/execute
```
Execute an action on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
object | UUID |  | **Required**. Object identifier.
action | UUID |  | **Variant**. Action identifier (takes priority over `code`).
code | STRING |  | **Variant**. Action code. Can be specified instead of the action identifier.
form | JSON |  | **Optional**. HTML form parameters in JSON format.

## State Type

```http request
POST /api/v1/state/type
```
Retrieve the list of object state types.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

## State

```http request
POST /api/v1/state
```
Retrieve the list of object states.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

## Object Type

```http request
POST /api/v1/type
```
Retrieve the list of object types.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

## Method

```http request
POST /api/v1/method
```
Retrieve the list of methods.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

### Get

```http request
POST /api/v1/method/get
```
Retrieve information about workflow methods.

At least **one** of the following parameters must be specified in the request body:

Name | Type | Description
------------ | ------------ | ------------
object | UUID | Object identifier
class | UUID | Class identifier
state | UUID | State identifier
classcode | STRING | Class code (instead of identifier)
statecode | STRING | State code (instead of identifier)

**Example:**

Request:
```http request
POST /api/v1/method/get HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

classcode=client&statecode=enabled
```

Response:
```json
[
  {"id":"57913c0f-6c46-4126-b812-cbcab16ebdf8","parent":null,"entity":"328286d2-15e9-432c-bf77-b056c34bd769","entitycode":"client","entityname":"Client","class":"3228f3af-323f-4301-bd30-2d1c8fca18d9","classcode":"client","classlabel":"Client","state":"f6a3d756-c72a-44e5-b7d2-baced1592e8e","statecode":"enabled","statelabel":"Enabled","action":"00000000-0000-4000-b003-000000000013","actioncode":"disable","actionname":"Disable","code":"enabled:disable","label":"Close","sequence":1,"visible":true},
  {"id":"36119d14-3517-4941-b18c-7ca95e1f5540","parent":null,"entity":"328286d2-15e9-432c-bf77-b056c34bd769","entitycode":"client","entityname":"Client","class":"3228f3af-323f-4301-bd30-2d1c8fca18d9","classcode":"client","classlabel":"Client","state":"f6a3d756-c72a-44e5-b7d2-baced1592e8e","statecode":"enabled","statelabel":"Enabled","action":"00000000-0000-4000-b003-000000000012","actioncode":"delete","actionname":"Delete","code":"enabled:delete","label":"Delete","sequence":2,"visible":true}
]
```

### List

```http request
POST /api/v1/method/list
```
Returns methods as a list.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

### Execute

```http request
POST /api/v1/method/execute
```
Execute a dynamic method on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
object | UUID |  | **Required**. Object identifier.
method | UUID |  | **Variant**. Method identifier (takes priority over `code`).
code | STRING |  | **Variant**. Action code. Can be specified instead of the method identifier.
params | JSON |  | **Optional**. HTML form parameters in JSON format.

* Note that the `code` parameter accepts an **action code**, not a method code.

**Example:**

Request:
```http request
POST /api/v1/method/execute HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"object": "308e1e11-1777-4fda-89de-1e103887e9a3", "code": "enable"}
```
