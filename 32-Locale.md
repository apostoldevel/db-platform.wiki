<!-- Wiki page: Section 32 | Source: Локализация.md -->

# Locale

The platform supports multiple languages (locales). You can list available locales, query the current locale, and switch between locales.

## API

#### List Locales

```http request
POST /api/v1/locale
```
Retrieve a list of available locales.

**Request parameters:**
NONE

**Response format (array of objects):**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Identifier.
code | STRING | Code (e.g., `en`, `ru`).
name | STRING | Name.
description | STRING | Description.

#### Current Locale

```http request
POST /api/v1/current/locale
```
Retrieve the identifier of the currently selected (active) language.

**Request parameters:**
NONE

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Identifier.
code | STRING | Code.
name | STRING | Name.
description | STRING | Description.

#### Set Locale

```http request
POST /api/v1/locale/set
```
Set the locale for the current session.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | Identifier.
code | STRING | en, ru | Code.

Parameter groups (provide one of the following):
- `<id>`
- `<code>`

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Identifier.
code | STRING | Code.
name | STRING | Name.
description | STRING | Description.

## Related

- [Session](Session) -- manage session parameters
- [Current Parameters](Current-Parameters) -- query current session settings
- [Resource](Resource) -- locale-aware resource storage
