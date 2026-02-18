<!-- Wiki page: Section 12 | Source: Динамический-метод.md -->

# Dynamic Methods

_A dynamic method is part of the system's [workflow](Workflow)._

A **dynamic method**, unlike a static one, can be added to the system through administration tools without making changes to the source code.

## API

* **Note** that the ability to call a method depends on the current state of the object. In other words, each object state has its own set of available methods.

* Calling a method in an incompatible object state will result in an error.

For information on how to retrieve the list of available actions, states, and methods for an object, see the [workflow endpoints](Workflow-Endpoints#method) page.

Dynamic methods can be invoked in several ways:

## Method 1

```http request
POST /api/v1/method/execute
```

Executes a dynamic method on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ | ------------
object | UUID | | **Required**. Object identifier.
method | UUID | | **Variable**. Method identifier takes priority over `code`.
code | STRING | | **Variable**. Action code. Can be specified instead of the method identifier.
params | JSON | | **Optional**. HTML form parameters in JSON format.

* Note that `code` accepts the action code, not the method code.

## Method 2

```http request
POST /api/v1/object/method/execute
```

Executes a dynamic method on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ | ------------
id | UUID | | **Required**. Object identifier.
method | UUID | | **Variable**. Method identifier takes priority over `code`.
code | STRING | | **Variable**. Action code. Can be specified instead of the method identifier.
params | JSON | | **Optional**. HTML form parameters in JSON format.

* Note that `code` accepts the action code, not the method code.

## Method 3

A more classical approach for REST architectural style.

```http request
POST /api/v1/<class>/<action>
```

Where:
  - `<class>` -- the object class code
  - `<action>` -- the action code

Executes a dynamic method on an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ | ------------
id | UUID | | **Required**. Object identifier.
params | JSON | | **Optional**. HTML form parameters in JSON format.

### Response Format

* The **response format** is not standardized and depends on the specific implementation of each method.

**Example:**

Request:
```http request
POST /api/v1/method/execute HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"object": "7bec5a74-0c6b-4315-8343-18832ec1e079", "code": "disable"}
```

Request:
```http request
POST /api/v1/object/method/execute HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"id": "7bec5a74-0c6b-4315-8343-18832ec1e079", "code": "disable"}
```

Request:
```http request
POST /api/v1/calendar/disable HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"id": "7bec5a74-0c6b-4315-8343-18832ec1e079"}
```
