<!-- Wiki page: Section 47 | Source: Геолокация-объекта.md -->

# Object Geolocation

GPS coordinates can be assigned to any object.

## API

```http request
POST /api/v1/object/geolocation
```
Get or set geolocation coordinates for an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
coordinates | JSON array | null OR json | **Variant**. JSON array of coordinate objects.

**`coordinates` format:**

Key | Type | Description
------------ | ------------ | ------------
code | STRING | **Optional**. Code. Defaults to `default`. Can be used as a location identifier (e.g. `home`, `work`).
latitude | NUMERIC | **Required**. Latitude.
longitude | NUMERIC | **Required**. Longitude.
accuracy | NUMERIC | **Optional**. Accuracy (altitude above sea level).
label | STRING | **Optional**. Label.
description | STRING | **Optional**. Description.
data | JSON | **Optional**. Arbitrary data in any format.

**NOTE**: If the `coordinates` value is not specified or is `null`, the method works as _Get_; otherwise it works as _Set_.

### Set

```http request
POST /api/v1/object/geolocation/set
```
Set geolocation coordinates for an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
coordinates | JSON array |  | **Required**. JSON array of coordinate objects.

**NOTE**: Geolocation coordinates are stored as a time-stamped history based on the date and time of addition.

### Get

```http request
POST /api/v1/object/geolocation/get
```
Retrieve the most recent geolocation coordinates for an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
code | STRING | | **Optional**. Code. Defaults to `default`. Can be used as a location identifier (e.g. `home`, `work`).
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

**NOTE**: The active time period can be affected by the `oper_date` (operation day date) value. See [Current Parameters](Current-Parameters).

**Response format:**

Key | Type | Description
------------ | ------------ | ------------
id | UUID | Record identifier.
object | UUID | Object identifier.
code | STRING | Code. Defaults to `default`. Can be used as a location identifier (e.g. `home`, `work`).
latitude | NUMERIC | Latitude.
longitude | NUMERIC | Longitude.
accuracy | NUMERIC | Accuracy (altitude above sea level).
label | STRING | Label.
description | STRING | Description.
data | JSON | Arbitrary data in any format.
validfromdate | TIMESTAMP | Validity period start date.
validtodate | TIMESTAMP | Validity period end date.

The `data` field format is arbitrary. If data was transmitted through the [Stream Server](https://github.com/apostoldevel/process-StreamServer), the `data` field will contain GPS device information in the `device` subfield.

**`data` format (when populated by Stream Server):**

```json
{
  "device": {
    "id": "uuid",
    "identity": "string",
    "serial": "string",
    "battery": 0
  }
}
```

**Example response:**
```json
{
  "id": "1a445b54-b28c-4b7b-b8de-3b19b380131a",
  "object": "697c3dfe-5d1f-4a68-8463-f7ebe1ea415f",
  "code": "default",
  "latitude": 54.7119513000032,
  "longitude": 20.5316411000007,
  "accuracy": 0,
  "label": "ANDROID-test",
  "description": null,
  "validfromdate": "2020-12-27T16:36:03.5391+03:00",
  "validtodate": "2020-12-27T17:08:05.090964+03:00",
  "data": {
    "device": {
      "id": "697c3dfe-5d1f-4a68-8463-f7ebe1ea415f",
      "serial": "test",
      "battery": 37,
      "identity": "ANDROID-test"
    }
  }
}
```

### List

```http request
POST /api/v1/object/geolocation/list
```
Retrieve geolocation coordinates as a list.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)
