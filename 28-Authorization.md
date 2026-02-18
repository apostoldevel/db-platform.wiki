<!-- Wiki page: Section 28 | Source: Авторизация.md -->

# Authorization

Check whether a user session is authorized.

This endpoint verifies if the given session code corresponds to a valid, active, and authorized session.

## API

```http request
POST /api/v1/authorize
```

**Request parameters:**

Field | Type | Description
------------ | ------------ | ------------
session | STRING | **Required**. Session code.

**Response fields:**

Field | Type | Description
------------ | ------------ | ------------
authorized | BOOLEAN | Authorization result: `true` if the session is valid and authorized, `false` otherwise.
message | STRING | Descriptive message (e.g., reason for denial).

## See Also

* [Authentication](27-Authentication) -- authenticating with session and secret
* [Sign In](23-Sign-In) -- obtaining a session code
* [Who Am I](29-Who-Am-I) -- retrieving the profile of the authorized user
