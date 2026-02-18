<!-- Wiki page: Section 33 | Source: Ресурс.md -->

# Resource

The system provides the ability to store string (or binary in BASE64 format) **resources** in a hierarchical tree structure with support for multiple languages (locales).

Each **resource** has a UUID (Universally Unique Identifier) that can be referenced from client application code.

To access a resource, you need to specify:
1. **Identifier** (`uuid`);
2. **Locale code** (`localecode`) -- if this parameter is omitted, the language will be determined either from the current session of the authorized user or from system settings.

## API

### Count

```http request
POST /api/v1/resource/count
```
Returns the number of resources, with optional data filtering.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

### Set

```http request
POST /api/v1/resource/set
```
Creates a new resource or updates an existing one.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Optional**. Resource identifier. You can provide your own or omit it for server-side generation.
root | UUID |  | **Optional**. Root node identifier. Pass `null` to create a root node or a resource without a tree structure.
node | UUID | | **Optional**. Parent node identifier. Pass `null` for a resource without a tree structure.
type | STRING | [MIME type](https://tools.ietf.org/html/rfc6838) | **Recommended**. Multipurpose Internet Mail Extensions (MIME) type.
name | STRING | | **Recommended**. Resource name.
description | STRING | | **Optional**. Resource description.
encoding | STRING | UTF-8, BASE64 | **Recommended**. Resource encoding.
data | STRING | | **Optional**. Resource data.
sequence | INTEGER | | **Optional**. Sort order within the current hierarchy level.
localecode | STRING | en, ru | **Optional**. Locale (language) code.

### Get

```http request
POST /api/v1/resource/get
```
Retrieve a resource.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Resource identifier.

**Response format:**

Name | Type | Description
------------ | ------------ |------------
id | UUID | Resource identifier.
root | UUID | Root node identifier.
node | UUID | Parent node identifier.
type | STRING | Multipurpose Internet Mail Extensions (MIME) type.
level | INTEGER | Nesting level in the tree hierarchy.
sequence | INTEGER | Sort order within the current hierarchy level.
name | STRING | Resource name.
description | STRING | Resource description.
encoding | STRING | Resource encoding (UTF-8, BASE64).
data | STRING | Resource data.
updated | TIMESTAMP | Date of last update.
locale | NUMERIC | Locale (language) identifier.
localecode | STRING | Locale (language) code.
localename | STRING | Locale (language) name.
localedescription | STRING | Locale (language) description.

### List

```http request
POST /api/v1/resource/list
```
Returns a list of resources.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

## Examples

### Example 1: Create a simple resource

Create a resource with Russian locale:

```http request
POST /api/v1/resource/set HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"localecode": "ru", "name": "text", "data": "Text content"}
```

### Example 2: Create a resource with a specific UUID

Create a resource with a predefined identifier and Russian locale:

```http request
POST /api/v1/resource/set HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"id": "553f7ab4-58c0-48ef-85f5-a10be1ce3c2d", "localecode": "ru", "name": "New", "data": "New resource"}
```

### Example 3: Add an English translation for the same resource

Using the same identifier, add an English locale version:

```http request
POST /api/v1/resource/set HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"id": "553f7ab4-58c0-48ef-85f5-a10be1ce3c2d", "localecode": "en", "name": "New", "data": "New resource"}
```

### Example 4: Create a child resource

Create a child node under the resource created in Example 2, forming a hierarchy:

```http request
POST /api/v1/resource/set HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"id":"a99d1bd5-5871-4bc9-87a7-2b92b399730e", "root": "553f7ab4-58c0-48ef-85f5-a10be1ce3c2d", "node": "553f7ab4-58c0-48ef-85f5-a10be1ce3c2d", "localecode": "ru", "name": "Child", "data": "Child resource"}
```

### Example 5: Create a deeper nested child resource

Create another child node, nested under the child from Example 4:

```http request
POST /api/v1/resource/set HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg
Content-Type: application/json

{"root": "553f7ab4-58c0-48ef-85f5-a10be1ce3c2d", "node": "a99d1bd5-5871-4bc9-87a7-2b92b399730e", "localecode": "ru", "name": "Child 2", "data": "Child resource 2"}
```

The resulting tree structure:

```
553f7ab4... (root)           -- "New" (ru/en)
  └── a99d1bd5... (child)    -- "Child" (ru)
        └── <auto-generated> -- "Child 2" (ru)
```

## Related

- [Locale](Locale) -- locale listing and switching
- [List Query Parameters](List-Query-Parameters) -- filtering, sorting, pagination
