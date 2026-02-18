<!-- Wiki page: Section 25 | Source: Восстановление-пароля.md -->

# Password Recovery

A user's password can be recovered in several ways:
- By email address;
- By phone number.

These are referred to as the **identifier** throughout this document.

> **NOTE**: The identifier (email, phone) must have been previously verified (confirmed) in the system.

Password recovery is a two-step process, with slight differences depending on the recovery method.

### Recovery by Email Address

* **Step 1**: The user submits their email address. If the specified email is found and verified in the system, a message is sent to it containing a link (URI) to the password reset page. The system returns a **recovery ticket**. Note that if the email is not found or not verified, a deliberately fake ticket is returned (to prevent determining whether a user with the specified email is registered).

* **Step 2**: After the user follows the link and enters a new password, the password reset method is called. It accepts three parameters: the **recovery ticket**, the **security answer**, and the new **password**. The first two parameters are embedded in the URI that the user followed.

**URI format:**
```
<schema>://<host:[port]>/user/password/recovery/<recovery-ticket>/<security-answer>
```

**Example:**
```http request
https://example.com/user/password/recovery/bc0d227a-a493-4382-9b47-32c48f8ef650/f444f0a5d3408ffb415f45cf09466845fe22b358
```

### Recovery by Phone Number

* **Step 1**: The user submits their phone number. If the specified number is found and verified in the system, an SMS/Push message is sent containing a numeric recovery code (the security answer). The system returns a **recovery ticket**. The ticket must be stored for later use. Note that if the phone number is not found or not verified, a deliberately fake ticket is returned (to prevent determining whether a user with the specified number is registered).

* **Step 2**: After receiving the code (security answer) from the sent message, the password reset method is called. It accepts three parameters: the **recovery ticket**, the **security answer**, and the new **password**.

> **NOTE**: Requests must be made on behalf of an OAuth2 client.

## API

### Initiate Password Recovery

```http request
POST /api/v1/user/password/recovery
```

Starts the password recovery procedure for a user.

**Request parameters:**

Name | Type | Description
------------ | ------------ | ------------
identifier | STRING | **Required**. User identifier (username, email, or phone).

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
ticket | UUID | Password recovery ticket.

### Verify Security Answer

```http request
POST /api/v1/user/security/answer
```

Validates the security answer against the recovery ticket.

**Request parameters:**

Name | Type | Description
------------ | ------------ | ------------
ticket | UUID | **Required**. Password recovery ticket.
securityanswer | STRING | **Required**. Security answer.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
result | BOOLEAN | Result of the request.
message | STRING | Message.

### Reset Password

```http request
POST /api/v1/user/password/reset
```

Resets the user's password.

**Request parameters:**

Name | Type | Description
------------ | ------------ | ------------
ticket | UUID | **Required**. Password recovery ticket.
securityanswer | STRING | **Required**. Security answer.
password | STRING | **Required**. New user password.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
result | BOOLEAN | Result of the request.
message | STRING | Message.

## Examples

**Recovery by email -- Step 1 (request recovery ticket):**
```http request
POST /api/v1/user/password/recovery HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated]...
Content-Type: application/json

{"identifier": "mail@example.com"}
```

**Recovery by email -- Step 2 (reset password):**
```http request
POST /api/v1/user/password/reset HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated]...
Content-Type: application/json

{"ticket": "bc0d227a-a493-4382-9b47-32c48f8ef650", "securityanswer": "f444f0a5d3408ffb415f45cf09466845fe22b358", "password": "NewPassword"}
```

**Recovery by phone -- Step 1 (request recovery ticket):**
```http request
POST /api/v1/user/password/recovery HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated]...
Content-Type: application/json

{"identifier": "79001234567"}
```

**Recovery by phone -- Step 2 (reset password with numeric code):**
```http request
POST /api/v1/user/password/reset HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated]...
Content-Type: application/json

{"ticket": "54587c84-063e-43d0-9160-27544c5d811e", "securityanswer": "337789", "password": "NewPassword"}
```

## See Also

* [Verification Codes](26-Verification-Codes) -- verifying email and phone before recovery
* [Sign In](23-Sign-In) -- logging in after password reset
* [Authorization (OAuth 2.0)](22-Authorization-OAuth2) -- obtaining an access token
