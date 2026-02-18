<!-- Wiki page: Section 31 | Source: Сессия.md -->

# Session

A session is created after a user is authorized in the system. Session parameters control the user's working context, including the document visibility scope, interface, locale, and operational date.

## API

```http request
POST /api/v1/session/set/<param>
```
Set parameters for the current session.

Where `<param>` is one of the following:

- `area` -- document visibility scope;
- `interface` -- interface;
- `locale` -- language;
- `oper_date` -- operational date (business day).

### Request Parameters for `area`, `interface`, `locale`

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** if code is not specified. Identifier. Takes priority over code.
code | STRING |  | **Required** if id is not specified. Code.

### Request Parameters for `oper_date`

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
oper_date | TIMESTAMP |  | **Required**. Switches the system to archive mode for the specified date. A value of `null` returns the system to normal mode.

## Usage Notes

- Setting `area` changes the document visibility scope for the current session. This determines which documents and objects the user can access.
- Setting `interface` switches the UI interface context.
- Setting `locale` changes the language for the current session. See also [Locale](Locale).
- Setting `oper_date` to a past date puts the system into archive mode, where all date-dependent operations use the specified date instead of the current date. Set to `null` to return to normal (current date) mode.

## Related

- [Current Parameters](Current-Parameters) -- query current session settings
- [Locale](Locale) -- locale listing and switching
