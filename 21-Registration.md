<!-- Wiki page: Section 21 | Source: Регистрация.md -->

# Registration

Register a new user in the system.

* To call this method, you must first obtain authorization credentials ([client credentials](https://github.com/apostoldevel/module-AuthServer#client-credentials)).

* This method is invoked by the authorization server during user registration.

## API

```http request
POST /api/v1/sign/up
```

**Parameters:**

Name | Type | Values | Description
------------ | ------------ | ------------ | ------------
type | STRING | entity, physical, individual | **Recommended**. Client type. Default: `physical`.
username | STRING | | **Required**. User login.
password | STRING | | **Required**. User password.
name | JSON object | | **Recommended**. Full company name / user's full name.
phone | STRING | | **Recommended**. Phone number.
email | STRING | | **Recommended**. Email address.
profile | JSON | | **Optional**. Additional user account information.
description | STRING | | **Optional**. Description.

**Format of `name`:**

Key | Type | Description
------------ | ------------ | ------------
name | STRING | **Recommended**. Full organization name / full name as a single string.
short | STRING | **Optional**. Short organization name.
first | STRING | **Recommended**. First name.
last | STRING | **Recommended**. Last name.
middle | STRING | **Optional**. Middle name (patronymic).

Field groups:
- `<name>` `[<short>]`
- `<first>` `<last>` `[<middle>]` `[<short>]`

**Format of `profile`:**

Key | Type | Description
------------ | ------------ | ------------
locale | UUID | **Optional**. Default locale identifier.
area | UUID | **Optional**. Default area (department) identifier.
interface | UUID | **Optional**. Default interface identifier.
email_verified | BOOLEAN | **Optional**. Whether the email address is verified.
phone_verified | BOOLEAN | **Optional**. Whether the phone number is verified.
picture | STRING | **Optional**. URL to the logo/avatar.

**Response fields:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Identifier of the created client.
userid | UUID | User account identifier.
uid | STRING | Username (login) of the user.
secret | STRING | User's secret code.

**Example:**

Request:
```http request
POST /api/v1/sign/up HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[abbreviated]...

{"type": "physical", "name": {"name": "User Name", "short": "UserName", "first": "User", "last": "Name"}, "phone": "79001234567", "email": "mail@example.com", "profile": {"locale": "00000000-0000-4001-a000-000000000002", "phone_verified": true}}
```

Successful response:
```json
{
  "id": "12538dba-da65-40a2-8cbb-466813579b44",
  "userid": "c12c2490-b79e-4758-a317-0b26b18688dd",
  "uid": "demo",
  "secret": "3d91...3ed3"
}
```

Error response:
```json
{
  "error": {
    "code": 400,
    "message": "An account with the email address \"mail@example.com\" is already registered."
  }
}
```

## See Also

* [Authorization (OAuth 2.0)](22-Authorization-OAuth2) -- obtaining an access token after registration
* [Sign In](23-Sign-In) -- logging in with credentials
* [Who Am I](29-Who-Am-I) -- retrieving the current user profile
