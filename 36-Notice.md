<!-- Wiki page: Section 36 | Source: Извещение.md -->

# Notice

A notice is a text message addressed to a system user. Notices can be associated with objects and carry a status indicating their lifecycle (created, delivered, read, accepted, declined).

## Status Codes

| Code | Name | Description |
|------|------|-------------|
| 0 | Created | The notice has been created. |
| 1 | Delivered | The notice has been delivered to the user. |
| 2 | Read | The notice has been read by the user. |
| 3 | Accepted | The notice has been accepted by the user. |
| 4 | Declined | The notice has been declined by the user. |

## API

### Set

```http request
POST /api/v1/notice/set
```
Adds a new notice or updates an existing one.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID | | **Required** only for the _Update_ action. Notice identifier.
userid | UUID | | **Required**. User account identifier.
object | UUID | | Object identifier.
text | STRING | | **Required**. Notice text.
category | STRING | | **Recommended**. Notice category. Defaults to `notice`.
status | INTEGER | 0, 1, 2, 3, 4 | **Recommended**. Notice status: 0 - created; 1 - delivered; 2 - read; 3 - accepted; 4 - declined. Default is 0.
data | JSON | | Data in arbitrary format.

**NOTE**: If the `id` key is not specified or is `null`, the action is treated as _Add_; otherwise it is treated as _Update_.

**NOTE**: Values of unspecified keys are treated as `null`.

**NOTE**: For the _Update_ action, you do not need to pass all keys -- only the ones that need to be changed.

**NOTE**: The response to this request will contain the data from the _Get_ action.

### Get

```http request
POST /api/v1/notice/get
```
Returns a notice.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Notice identifier.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | `*` Notice identifier.
userid | UUID | `*` User account identifier.
object | UUID | Object identifier.
entity | UUID | Entity identifier.
entitycode | STRING | Entity code.
entityname | STRING | Entity name.
class | UUID | Class identifier.
classcode | STRING | Class code.
classlabel | STRING | Class label.
type | UUID | Type identifier.
typecode | STRING | Type code.
typename | STRING | Type name.
typedescription | STRING | Type description.
label | STRING | Object label.
text | STRING | `*` Notice text.
category | STRING | `*` Notice category.
status | INTEGER | `*` Notice status.
statuscode | STRING | `*` Notice status code.
created | TIMESTAMP | `*` Date and time the notice was created.
updated | TIMESTAMP | `*` Date and time the notice was last updated.
data | JSON | Data in arbitrary format.

`*` -- Cannot be empty.

### Count

```http request
POST /api/v1/notice/count
```
Returns the number of notices, with optional data filtering.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

### List

```http request
POST /api/v1/notice/list
```
Returns notices as a list.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

## Related

- [Notification](Notification) -- system notifications about object changes
- [Comment](Comment) -- hierarchical comments on objects
- [Event Log](Event-Log) -- system event log
- [List Query Parameters](List-Query-Parameters) -- filtering, sorting, pagination
