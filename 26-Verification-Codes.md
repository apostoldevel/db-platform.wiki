<!-- Wiki page: Section 26 | Source: Коды-подтверждения.md -->

# Verification Codes

Verification codes are used to verify a user's email address and phone number.

## API

### Generate Verification Code

```http request
POST /api/v1/verification/<agent>/code
```

Create and retrieve a verification code.

Where `<agent>`:
- `mail` -- for email address verification;
- `phone` -- for phone number verification.

**Request parameters:**

Name | Type | Values | Description
------------ | ------------ | ------------ | ------------
code | STRING | | **Optional**. Verification code. If not provided, the system will generate one automatically.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
id | UUID | Record identifier.
type | STRING | Type: `mail` -- email address; `phone` -- phone number.
code | STRING | Verification code.
used | BOOL | Whether the code has been used: true/false.
validfromdate | TIMESTAMP | Start date of the validity period.
validtodate | TIMESTAMP | End date of the validity period.

### Confirm Verification Code

```http request
POST /api/v1/verification/<agent>/confirm
```

Validates the verification code.

Where `<agent>`:
- `mail` -- email address;
- `phone` -- phone number.

**Request parameters:**

Name | Type | Values | Description
------------ | ------------ | ------------ | ------------
code | STRING | | **Required**. Verification code.

**Response format:**

Field | Type | Description
------------ | ------------ | ------------
result | BOOL | Result: true/false.
message | STRING | Error message text.

### Get Verification Code

```http request
POST /api/v1/verification/get
```

Returns a specific verification code record.

**Request parameters:**

Name | Type | Values | Description
------------ | ------------ | ------------ | ------------
id | UUID | | **Required**. Record identifier.
fields | JSON array | | **Optional**. Array of JSON strings specifying which fields to return. If not provided, all fields are returned.

### List Verification Codes

```http request
POST /api/v1/verification/list
```

Returns a list of verification codes.

**Request parameters:**

See [List Query Parameters](10-API-Introduction) for common filtering, sorting, and pagination options.

## See Also

* [Registration](21-Registration) -- user registration with optional email/phone verification
* [Password Recovery](25-Password-Recovery) -- recovering passwords using verified email or phone
