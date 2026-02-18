<!-- Wiki page: Section 22 | Source: Авторизация-(OAuth-2.0).md -->

# Authorization (OAuth 2.0)

The [authorization server](https://github.com/apostoldevel/module-AuthServer) is responsible for authorization in the system. A successful authorization results in an _access token_.

The **access token** is required for [API access](10-API-Introduction).

Authorization can be performed in several ways. One of them is authorization using [resource owner credentials](https://github.com/apostoldevel/module-AuthServer#resource-owner-credentials).

### Obtaining an Access Token

Example request:

* **http request:**
```http request
POST /oauth2/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Authorization: Basic Y2xpZW50X2lkOnNlY3JldF9pZAo=

grant_type=password&username=test&password=test_pass&scope=http%3A%2F%2Flocalhost:8080&access_type=offline
```

The response will contain an access token (`access_token`). The access token is also stored in a Cookie.

Example response:
```json
{
  "scope": "http://localhost:8080",
  "secret": "uIfRbDlz0HzW+A6x0HwvXMW1kkMl8TY/bJtxKIpSPVvX7U6+IgqpKVTKp3WlaTF2",
  "session": "6e70656f6a67077c20fdc4e0e7c59131f1089cd5",
  "expires_in": 3600,
  "token_type": "Bearer",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated]._9qVG2akzJLypSZzjzWV-kYKEw12NeSvtzrbChx9JV4",
  "refresh_token": "8BnCTdZx4RnHcmFKxomyP/H6DZWFDvnQGnkJxMcyiQy94hR1YLa7IR8XlSEGi4NnFrxN0roT"
}
```

> **NOTE**: The access token is issued for **1 hour** (`expires_in: 3600` seconds).

### Refreshing the Access Token

When the access token expires, use the `refresh_token` grant type to obtain a new one without re-entering credentials.

Example request:

* **http request:**
```http request
POST /oauth2/token HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded
Authorization: Basic Y2xpZW50X2lkOnNlY3JldF9pZAo=

refresh_token=8BnCTdZx4RnHcmFKxomyP%2FH6DZWFDvnQGnkJxMcyiQy94hR1YLa7IR8XlSEGi4NnFrxN0roT&grant_type=refresh_token
```

The response format is the same as for the initial token request, containing a new `access_token` and `refresh_token`.

## Grant Types Summary

| Grant Type | Description | Parameters |
|------------|-------------|------------|
| `password` | Authenticate with username and password | `grant_type`, `username`, `password`, `scope`, `access_type` |
| `refresh_token` | Refresh an expired access token | `grant_type`, `refresh_token` |

## See Also

* [Sign In](23-Sign-In) -- session-based login endpoint
* [Authentication](27-Authentication) -- session authentication
* [Authorization](28-Authorization) -- session authorization check
