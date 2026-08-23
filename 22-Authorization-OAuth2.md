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

## The system client, and what a client secret is worth

Some server-side work needs more authority than the caller has: issuing an
authorization code substitutes the signed-in user, and `GetSession` requires the
*substitute user* ACL bit, which an ordinary user does not hold. The platform
reaches that authority by signing in as the **system client** --
`oauth2_system_client_id()`, which returns `current_database()`.

Signing in needs a password, and here is the part worth stating plainly, because
nothing in the platform says it out loud:

> **An OAuth 2.0 client secret is the password of a database user, and that user is
> a member of the group `system`.**

The pairing is not made by the platform. It is a convention of the configuration
layer, which every project repeats:

```sql
-- configuration/<project>/oauth2.sql
SELECT AddMemberToGroup(CreateUser(code, secret, name, null, null, name, false, true),
                        GetGroup('system'))
  FROM oauth2.audience;
```

One row of `db.user` per row of `oauth2.audience`, the client's `code` as the
username and its `secret` as the password. Three things follow, and all three have
cost somebody a day:

1. **The platform depends on a `db.user` it does not create.** Audiences exist only
   after platform initialisation, so the pairing cannot live in the platform. Miss
   that statement and the two failures look nothing alike: a missing row in
   `oauth2.audience` answers `The system OAuth 2.0 client was not FOUND`, while a
   missing *user* for a client that is present answers `The authorization server is
   not configured correctly` -- and only the event log says which client, and that
   the fix is to re-run `CreateUser` for it.

2. **A leaked `client_secret` is a sign-in, not just an API credential.** It is the
   password of a member of `system`. Anything that treats a client secret as
   low-value -- putting it in a front-end bundle, a CI variable printed on failure,
   a log line -- hands over an account. RFC 6749 §2.1 already says a browser-based
   application cannot keep one; this is why it matters more here than the RFC
   implies.

3. **Rotating the secret in `oauth2.audience` alone breaks the pairing silently.**
   The audience gets the new secret, the user keeps the old password, and they no
   longer agree. Re-run `CreateUser` for that client whenever the secret changes.

   Point 3 used to be worse than a broken elevation. `SignIn` counts a failure
   against the user -- `input_error` goes up, and at five it writes `lock_date` up
   to ten hours ahead. The system user is the one messaging and verification codes
   run as, so a rotated secret turned every request that reached the elevation into
   a failed login of that user, and five of them took the whole system's outbound
   mail down for the rest of the working day. `daemon.authorization_code` now asks
   `CheckPassword` first, which answers the same question and touches no counter,
   so a divergence reports itself instead of locking an account.

## See Also

* [Sign In](23-Sign-In) -- session-based login endpoint
* [Authentication](27-Authentication) -- session authentication
* [Authorization](28-Authorization) -- session authorization check
