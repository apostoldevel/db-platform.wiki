<!-- Wiki page: Section 44 | Source: Файлы-объекта.md -->

# Object Files

A file can be associated with any object in the system. If the file content is non-empty, the file is automatically exported from the database to the [FileServer](https://github.com/apostoldevel/module-FileServer) storage, making it available for download via a direct link. The download URL is provided in the `link` field.

## API

```http request
POST /api/v1/object/file
```
Get or set the association between an object and a file on the server, or the file content itself.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID | | **Required**. Object identifier.
files | JSON array | null OR json | **Variant**. JSON array of objects describing the files.

**`files` format:**

Key | Type | Description
------------ | ------------ | ------------
name | STRING | **Required**. File name on the server (without path).
path | STRING | **Optional**. File path. Default: `/`.
size | INTEGER | **Optional**. File size (be careful with null or 0).
date | TIMESTAMP | **Optional**. File date and time.
data | BASE64 | **Optional**. File content (if needed).
hash | STRING | **Optional**. File hash.
text | STRING | **Optional**. File description.
type | STRING | **Optional**. File type.

**NOTE**: If the `files` value is not specified or is `null`, the method works as _Get_; otherwise it works as _Set_.

### Set

```http request
POST /api/v1/object/file/set
```
Set the association between an object and a file on the server.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID | | **Required**. Object identifier.
files | JSON array | | **Required**. JSON array of objects describing the files.

**NOTE**: Omitted keys are treated as `null`.

**NOTE**: If the `size` key is not specified or equals zero, the action is treated as _Delete_.

**Example request:**

```http request
POST /api/v1/object/file/set HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{
   "id":"29ece761-f1d8-4957-8ce9-de27b319a7fa",
   "files":[
      {
         "name": "icon.jpg",
         "path": "/public",
         "size": 2245,
         "date": "2019-06-21T06:32:54.317Z",
         "text": "icon.jpg",
         "type": "data:image/jpeg;base64,",
         "data": "<BASE64 encoded data>"
      }
   ]
}
```

### Get

```http request
POST /api/v1/object/file/get
```
Retrieve the association between an object and a file on the server.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID | | **Required**. Object identifier.
name | STRING |  | **Required**. File name on the server.
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
object | UUID | Object identifier.
name | STRING | File name on the server (without path).
path | STRING | File path. Default: `/`.
size | INTEGER | File size (be careful with null or 0).
date | TIMESTAMP | File date and time.
data | BASE64 | File content (if present).
link | STRING | Direct download link. See: [FileServer](https://github.com/apostoldevel/module-FileServer).
hash | STRING | File hash.
text | STRING | File description.
type | STRING | File type.
loaded | TIMESTAMP | When the file was uploaded to the server.

**Example request:**

```http request
POST /api/v1/object/file/get HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{
   "object": "29ece761-f1d8-4957-8ce9-de27b319a7fa",
   "name": "icon.jpg",
   "path": "/public"
}
```

**Example response:**
```json
{
   "object": "29ece761-f1d8-4957-8ce9-de27b319a7fa",
   "name": "icon.jpg",
   "path": "/public/",
   "size": 2245,
   "date": "2019-06-21T06:32:54.317",
   "data": "<BASE64 encoded data>",
   "link": "/file/29ece761-f1d8-4957-8ce9-de27b319a7fa/public/icon.jpg",
   "hash": null,
   "text": "icon.jpg",
   "type": "data:image/jpeg;base64,",
   "loaded": "2021-04-05T21:12:19.417855"
}
```

### List

```http request
POST /api/v1/object/file/list
```
Retrieve file associations for an object as a list.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)
