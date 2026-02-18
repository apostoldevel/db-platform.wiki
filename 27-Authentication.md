<!-- Wiki page: Section 27 | Source: Аутентификация.md -->

# Authentication

Authenticate a user by session code and session secret.

Authentication verifies the identity of a user who has already signed in, using the session credentials obtained during [Sign In](23-Sign-In). A successful authentication returns an authorization code that can be exchanged for an access token.

## API

```http request
POST /api/v1/authenticate
```

**Request parameters:**

Field | Type | Description
------------ | ------------ | ------------
session | STRING | **Required**. Session code.
secret | STRING | **Required**. Session secret.
agent | STRING | **Optional**. User agent (browser).
host | STRING | **Optional**. IP address.

**Response fields:**

Field | Type | Description
------------ | ------------ | ------------
code | STRING | Authorization code for obtaining an access token.

## See Also

* [Sign In](23-Sign-In) -- obtaining session and secret codes
* [Authorization](28-Authorization) -- checking whether a session is authorized
* [Authorization (OAuth 2.0)](22-Authorization-OAuth2) -- exchanging the authorization code for an access token
