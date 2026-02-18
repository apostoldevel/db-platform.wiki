<!-- Wiki page: Section 29 | Source: Кто-я?.md -->

# Who Am I

Retrieve information about the currently authorized user.

## API

```http request
POST /api/v1/whoami
```

**Request parameters:**
NONE

**Response fields:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Client identifier. May be `null` if the user account is not associated with a client (e.g., when logged in as a system administrator).
userid | UUID | User account identifier.
suid | UUID | System user account identifier.
admin | BOOLEAN | Whether the user has system administrator privileges.
guest | BOOLEAN | Whether this is a guest login.
profile | JSON | User account profile.
name | JSON | Client name.
email | JSON | Client email directory.
phone | JSON | Client phone directory.
session | JSON | Current session information.
locale | JSON | Locale settings.
area | JSON | Area (department/zone) settings.
interface | JSON | Interface settings.

### Profile Object

Field | Type | Description
------------ | ------------ | ------------
id | UUID | User account identifier.
username | STRING | Login name.
name | STRING | Full name.
family_name | STRING | Last name (family name).
given_name | STRING | First name (given name).
patronymic_name | STRING | Middle name (patronymic).
email | STRING | Email address used for login.
email_verified | BOOLEAN | Whether the email address is verified.
phone | STRING | Phone number used for login.
phone_verified | BOOLEAN | Whether the phone number is verified.
session_limit | INTEGER | Maximum number of concurrent open sessions allowed.
created | TIMESTAMP | Account creation timestamp.
locale | STRING | Default locale code.
locale_code | STRING | Default locale code (display).
area | STRING | Default area (department) code.
area_code | STRING | Default area code (display).
interface | STRING | Default interface (workplace) code.
interface_code | STRING | Default interface code (display).
description | STRING | User description.
picture | STRING | URL to the avatar/logo.
passwordchange | BOOLEAN | Whether the user must change their password on next login.
passwordnotchange | BOOLEAN | Whether the user is prohibited from changing their own password.
system | BOOLEAN | Whether this is a system user (database user).
readonly | BOOLEAN | Whether the account is read-only.
status | INTEGER | User status code.
statustext | STRING | User status text (e.g., `active`).
state | INTEGER | User state code.
statetext | STRING | User state text (e.g., `online`, `offline`).
lock_date | TIMESTAMP | User lock date.
expiry_date | TIMESTAMP | Password expiration date.
lc_ip | STRING | IP address of the last connection.
input_count | NUMERIC | Total successful login count.
input_last | TIMESTAMP | Timestamp of the last successful login.
input_error | NUMERIC | Current consecutive failed login attempts.
input_error_last | TIMESTAMP | Timestamp of the last failed login attempt.
input_error_all | NUMERIC | Total number of failed login attempts.
scope | UUID | Scope identifier.
scope_code | STRING | Scope code.
scope_name | STRING | Scope name.
scope_description | STRING | Scope description.

<details>
  <summary>Full response example</summary>

```json
{
   "id": null,
   "userid": "00000000-0000-4000-a001-000000000001",
   "suid": "00000000-0000-4000-a001-000000000001",
   "admin": true,
   "guest": false,
   "profile": {
      "id": "00000000-0000-4000-a001-000000000001",
      "username": "admin",
      "name": "Administrator",
      "given_name": null,
      "family_name": null,
      "patronymic_name": null,
      "email": null,
      "email_verified": false,
      "phone": null,
      "phone_verified": false,
      "session_limit": 0,
      "created": "2023-12-29T19:29:37.988788",
      "locale": "00000000-0000-4001-a000-000000000001",
      "locale_code": "en",
      "area": "00000000-0000-4003-a001-000000000001",
      "area_code": "database",
      "interface": "00000000-0000-4004-a000-000000000003",
      "interface_code": "guest",
      "description": "System administrator",
      "picture": null,
      "passwordchange": true,
      "passwordnotchange": false,
      "system": true,
      "readonly": false,
      "status": 2,
      "statustext": "active",
      "state": 0,
      "statetext": "offline",
      "lock_date": null,
      "expiry_date": null,
      "lc_ip": null,
      "input_count": 7,
      "input_last": "2025-11-11T17:32:11.991479",
      "input_error": 0,
      "input_error_last": "2025-03-06T17:08:50.837943",
      "input_error_all": 1,
      "scope": "00000000-0000-4006-a000-000000000000",
      "scope_code": "database",
      "scope_name": "database",
      "scope_description": "Scope of the current database."
   },
   "name": {
      "name": null,
      "short": null,
      "first": null,
      "last": null,
      "middle": null
   },
   "email": null,
   "phone": null,
   "favorites": null,
   "balance": {},
   "subscriptions": null,
   "accounts": null,
   "session": {
      "code": "cc29a2965f09b725fb198929bf3996d2a37b04e7",
      "created": "2024-10-13T16:23:55.936515",
      "updated": "2024-10-13T16:23:55.936515",
      "agent": "DataGrip 2024.2.2",
      "host": null
   },
   "locale": {
      "id": "00000000-0000-4001-a000-000000000001",
      "code": "en",
      "name": "English",
      "description": "English language"
   },
   "scope": {
      "id": "00000000-0000-4006-a000-000000000000",
      "code": "database",
      "name": "database",
      "description": "Scope of the current database."
   },
   "area": {
      "id": "00000000-0000-4003-a001-000000000001",
      "parent": "00000000-0000-4003-a001-000000000000",
      "type": "00000000-0000-4002-a001-000000000000",
      "scope": "00000000-0000-4006-a000-000000000000",
      "code": "database",
      "name": "Default",
      "description": null,
      "level": 2,
      "sequence": 1,
      "validfromdate": "2023-12-29T19:29:37.972929",
      "validtodate": "4433-12-31T00:00:00"
   },
   "interface": {
      "id": "00000000-0000-4004-a000-000000000003",
      "code": "guest",
      "name": "Guests",
      "description": "Guest interface"
   }
}
```
</details>

## See Also

* [Sign In](23-Sign-In) -- logging in to obtain a session
* [Authorization](28-Authorization) -- checking session authorization status
* [Registration](21-Registration) -- creating a new user account
