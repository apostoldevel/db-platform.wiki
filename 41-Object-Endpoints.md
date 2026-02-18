<!-- Wiki page: Section 41 | Source: Конечные-точки-объекта.md -->

# Object Endpoints

Generic CRUD endpoints for working with objects.

## API

```http request
POST /api/v1/object/<action>
```

Where `<action>` is one of:
- `count` (_Count_)
- `set` (_Set_ -- _Add_ or _Edit_)
- `get` (_Get_)
- `list` (_List_)

### Count

```http request
POST /api/v1/object/count
```
Returns the number of objects, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

### Set

```http request
POST /api/v1/object/set
```
Create or update an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Object identifier.
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Recommended**. Object type code.
label | STRING |  | **Recommended**. Object label.
data | STRING |  | **Optional**. Object data.

**NOTE**: If the `id` key is not specified or is `null`, the action is treated as _Add_; otherwise it is treated as _Edit_.

**NOTE**: Omitted keys are treated as `null`.

**NOTE**: For the _Edit_ action, you do not need to send all keys -- only those that need to be changed.

**NOTE**: The response will contain the data returned by the _Get_ action.

### Get

```http request
POST /api/v1/object/get
```
Retrieve object data.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Object identifier.
parent | UUID | Parent object identifier.
entity | UUID | Entity identifier.
entitycode | STRING | Entity code.
class | UUID | Class identifier.
classcode | STRING | Class code.
classlabel | STRING | Class label.
type | UUID | Type identifier.
typecode | STRING | Type code.
typename | STRING | Type name.
typedescription | STRING | Type description.
label | STRING | Label.
data | STRING | Data.
statetype | UUID | State type.
statetypecode | STRING | State type code.
statetypename | STRING | State type name.
state | UUID | State.
statecode | STRING | State code.
statelabel | STRING | State label.
lastupdate | TIMESTAMP | Last modification date.
owner | UUID | Owner account identifier.
ownercode | STRING | Owner account code (login).
ownername | STRING | Owner account name.
created | TIMESTAMP | Physical date (creation date).
oper | UUID | Operator account identifier.
opercode | STRING | Operator account code (login).
opername | STRING | Operator account name.
operdate | TIMESTAMP | Logical date (operation date).

### List

```http request
POST /api/v1/object/list
```
Retrieve object data as a list, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

### Object Class

```http request
POST /api/v1/object/class
```
Returns the class of an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.

### Object Type

```http request
POST /api/v1/object/type
```
Returns the type of an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

### Object State

```http request
POST /api/v1/object/state
```
Returns the state of an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

### Object Methods

```http request
POST /api/v1/object/method
```
Returns the methods available for an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.

### Execute Method

```http request
POST /api/v1/object/method/execute
```
Execute a dynamic method on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
method | UUID |  | **Variant**. Method identifier (takes priority over `code`).
code | STRING |  | **Variant**. Action code. Can be specified instead of the method identifier.
params | JSON |  | **Optional**. HTML form parameters in JSON format.

* Note that the `code` parameter accepts an **action code**, not a method code.

### Execute Action

```http request
POST /api/v1/object/action/execute
```
Execute an action on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
action | UUID |  | **Variant**. Action identifier (takes priority over `code`).
code | STRING |  | **Variant**. Action code. Can be specified instead of the action identifier.
params | JSON |  | **Optional**. HTML form parameters in JSON format.

### Force Delete

```http request
POST /api/v1/object/delete/force
```
Forcibly "deletes" a document (bypassing workflow events).

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
