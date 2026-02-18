<!-- Wiki page: Section 42 | Source: Группы-объекта.md -->

# Object Groups

Objects in the system can be organized into groups.

## API

```http request
POST /api/v1/object/group/<action>
```

Where `<action>` is one of:
- `count` (_Count_)
- `set` (_Set_ -- _Add_ or _Edit_)
- `get` (_Get_)
- `list` (_List_)

### Count

```http request
POST /api/v1/object/group/count
```
Returns the number of object groups, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

### Set

```http request
POST /api/v1/object/group/set
```
Create or update an object group.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Group identifier.
code | STRING |  | **Recommended**. Code.
name | STRING |  | **Required**. Name.
description | STRING |  | **Optional**. Description.

**NOTE**: If the `id` key is not specified or is `null`, the action is treated as _Add_; otherwise it is treated as _Edit_.

**NOTE**: Omitted keys are treated as `null`.

**NOTE**: For the _Edit_ action, you do not need to send all keys -- only those that need to be changed.

**NOTE**: The response will contain the data returned by the _Get_ action.

### Get

```http request
POST /api/v1/object/group/get
```
Retrieve group data.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Variant**. Group identifier (takes priority over group code).
code | STRING |  | **Variant**. Group code.
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Group identifier.
owner | UUID | Account identifier (group owner).
code | STRING | Code.
name | STRING | Name.
description | STRING | Description.

### List

```http request
POST /api/v1/object/group/list
```
Retrieve object groups as a list, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

## Group Members

```http request
POST /api/v1/object/group/member/<action>
```

Where `<action>` is one of:
- `add` (_Add_)
- `delete` (_Delete_)

### Members

```http request
POST /api/v1/object/group/member
```
Retrieve the list of objects that are members of a group.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Variant**. Group identifier (takes priority over group code).
code | STRING |  | **Variant**. Group code.

**Response format:**

Returns a list of [Object](41-Object-Endpoints) records.

### Add

```http request
POST /api/v1/object/group/member/add
```
Add an object to a group.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Variant**. Group identifier (takes priority over group code).
code | STRING |  | **Variant**. Group code.
object | UUID |  | **Required**. Object identifier.

### Delete

```http request
POST /api/v1/object/group/member/delete
```
Remove an object from a group.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Variant**. Group identifier (takes priority over group code).
code | STRING |  | **Variant**. Group code.
object | UUID |  | **Required**. Object identifier.

**NOTE**: If all objects are removed from a group, the group itself is automatically deleted.
