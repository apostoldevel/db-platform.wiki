<!-- Wiki page: Section 39 | Source: КЛАДР.md -->

# KLADR

**KLADR** (Russian:KLADR -- Klassifikator Adresov Rossiyskoy Federatsii) is the Russian Address Classifier maintained by the Federal Tax Service of Russia. It was originally created for distributing territories among tax inspectorates and for automated mailing of correspondence.

The system integrates the KLADR directory for convenient creation of postal addresses (using the `address` class). The directory is implemented as a tree of addresses. The implementation depth goes down to the street level.

## KLADR Code Format

The KLADR code consists of the following segments:

| FF | SS | RRR | GGG | PPP | UUUU |
| :---: | :----: | :-----: | :-----: | :------: | :------: |
| Country code | Federal subject code | District code | City code | Locality code | Street code |

The full code is formed by concatenating all segments: `FF SS RRR GGG PPP UUUU` (without spaces in actual usage).

## API

### Get

```http request
POST /api/v1/kladr/get
```
Returns an address entry from the KLADR directory.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | NUMERIC |  | **Required**. Directory entry identifier.
fields | JSON array |  | **Optional**. A JSON array of field names to return. If not specified, the query returns all fields.

### List

```http request
POST /api/v1/kladr/list
```
Returns the KLADR address directory as a list.

**Request parameters:**
[Common list query parameters](List-Query-Parameters)

### History

```http request
POST /api/v1/kladr/history
```
Returns the history from the KLADR address directory.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | NUMERIC |  | **Variadic**. Directory entry identifier. Takes priority over `code`.
code | STRING |  | **Variadic**. Code from the address directory: FF SS RRR GGG PPP UUUU.

**Code description:**

| FF | SS | RRR | GGG | PPP | UUUU |
| :---: | :----: | :-----: | :-----: | :------: | :------: |
| Country code | Federal subject code | District code | City code | Locality code | Street code |

### String

```http request
POST /api/v1/kladr/string
```
Returns an address from the KLADR directory as a formatted string.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
code | STRING |  | **Required**. Code from the address directory: FF SS RRR GGG PPP UUUU.
short | INTEGER |  | **Optional**. Abbreviation mode: 0 - none; 1 - left; 2 - right.
level | INTEGER |  | **Optional**. Nesting level limit.

## Usage Notes

- The KLADR directory is a hierarchical tree. Querying with a partial code (e.g., only the federal subject code) returns higher-level entries.
- The `short` parameter in the `/string` endpoint controls how abbreviations are applied to address components (e.g., shortening "region" to "reg." on the left or right side).
- The `level` parameter limits how deep into the hierarchy the formatted string goes (e.g., stop at the city level without including the street).

## Related

- [List Query Parameters](List-Query-Parameters) -- filtering, sorting, pagination
