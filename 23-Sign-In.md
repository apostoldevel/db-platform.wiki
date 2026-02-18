<!-- Wiki page: Section 23 | Source: Вход-в-систему.md -->

# Sign In

Log in to the system using the provided user credentials.

* Note that the presence of an access token (user token) indicates that a login has already been performed.

* This method is invoked by the authorization server during login. Calling the method directly will result in an error.

* To log in to the system, use the authorization server endpoints: [Resource Owner Credentials](https://github.com/apostoldevel/module-AuthServer#resource-owner-credentials).

## API

```http request
POST /api/v1/sign/in
```

**Parameters:**

Field | Type | Description
------------ | ------------ | ------------
username | STRING | **Variadic**. Username (personal code).
phone | STRING | **Variadic**. Phone number.
email | STRING | **Variadic**. Email address.
password | STRING | **Variadic**. Password. If `username` is a personal code, then `password` must contain the SHA1 hash of the user's secret code: SHA1(`secret`).
agent | STRING | **Ignored**. User agent (browser). This value is set by the system automatically.
host | STRING | **Ignored**. IP address. This value is set by the system automatically.

**Login variants:**
- `<username>` + `<password>`
- `<phone>` + `<password>`
- `<email>` + `<password>`

**Response fields:**

Field | Type | Description
------------ | ------------ | ------------
session | STRING | Session code.
code | STRING | Authorization code for obtaining an access token via the OAuth 2.0 protocol.
secret | STRING | Secret key (not to be confused with the user's secret code) for HMAC-SHA256 signing.

**Example:**

Request:
```http request
POST /api/v1/sign/in HTTP/1.1
Host: localhost:8080
Content-Type: application/json

{"username": "user", "password": "user"}
```

Successful response:
```json
{
  "session": "149d2ae6fa3f82eda21f7dba21824f199d508343",
  "code": "0s4mI+o6tKbubsOirzgxl24/SVoWI8L3ruJYUz/J0+SjbnW12oF9kVe1B642Uw8P",
  "secret": "pkPm5zmHKj04Xr/NH1nKr6ZEUqOfyacC79HLFIQTrBgA6ApbgBvGiJlMBy4XBApt"
}
```

Error response:
```json
{
  "error": {
    "code": 401,
    "message": "Login failed. Please check your username and re-enter your password."
  }
}
```

## See Also

* [Authorization (OAuth 2.0)](22-Authorization-OAuth2) -- obtaining an access token
* [Sign Out](24-Sign-Out) -- logging out and closing the session
* [Authentication](27-Authentication) -- session authentication
* [Who Am I](29-Who-Am-I) -- retrieving the current user profile
