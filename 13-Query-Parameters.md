<!-- Wiki page: Section 13 | Source: Параметры-запроса-для-списка.md -->

# List Query Parameters

For endpoints that return data as a list (`/<endpoint>/list`) and record counts (`/<endpoint>/count`), a common set of rules and parameters applies:

Name | Type | Value | Description
------------ | ------------ | ------------ | ------------
fields | JSON | Array of strings | List of fields. If omitted, all available fields are returned.
search | JSON | Array of objects | Conditions for data selection.
filter | JSON | Object | Data filter as key/value pairs. The key is the field name. `filter` is a shorthand form of `search`.
reclimit | INTEGER | Number | Returns no more than the specified number of rows (may be fewer if the query itself produces fewer rows). Default: 500. To disable reclimit, pass a value <= 0. For `/<endpoint>/count` requests, the condition `reclimit: 0` is added automatically.
recoffset | INTEGER | Number | Skips the specified number of rows in the query.
orderby | JSON | Array of strings | Sort order (list of fields). `ASC` and `DESC` modifiers are allowed (e.g., `["field1", "field2 ASC", "field3 DESC"]`).

## The `search` Parameter

Key | Type | Required | Description
------------ | ------------ | ------------ | ------------
condition | STRING | NO | Logical condition. Can only be `AND` (default) or `OR`.
field | STRING | YES | Name of the field to which the condition is applied.
compare | STRING | NO | Comparison operator. Must be one of: `EQL`, `NEQ`, `LSS`, `LEQ`, `GTR`, `GEQ`, `GIN`, `AND`, `OR`, `XOR`, `NOT`, `ISN`, `INN`, `LKE`, `IKE`, `SIM`, `PSX`, `PSI`, `PSN`, `PIN`.
value | STRING | YES/NO | The value to search for.
valarr | JSON | YES/NO | Values to search for as an array. If `valarr` is specified, the `compare` and `value` keys are ignored.
lstr | STRING | `(` | Left bracket.
rstr | STRING | `)` | Right bracket.

## Comparison Operators (`compare`)

Value | Description | SQL Equivalent
------------ | ------------ | ------------
EQL | Equal to (default). | `=`
NEQ | Not equal to. | `!=`
LSS | Less than. | `<`
LEQ | Less than or equal to. | `<=`
GTR | Greater than. | `>`
GEQ | Greater than or equal to. | `>=`
GIN | JSON containment search. | `@>`
AND | Bitwise AND. | `&`
OR  | Bitwise OR. | `\|`
XOR | Bitwise XOR. | `#`
NOT | Bitwise NOT. | `~`
ISN | IS NULL (when value is null). The `value` key must be omitted. | `IS NULL`
INN | IS NOT NULL (when value is not null). The `value` key must be omitted. | `IS NOT NULL`
LKE | LIKE -- the `value` key must include the `%` wildcard in the appropriate position. | `LIKE`
IKE | ILIKE -- case-insensitive LIKE. | `ILIKE`
SIM | Regular expression: SIMILAR TO. | `SIMILAR TO`
PSX | POSIX regular expression (case-sensitive match). | `~`
PSI | POSIX regular expression (case-insensitive match). | `~*`
PSN | POSIX regular expression (case-sensitive non-match). | `!~`
PIN | POSIX regular expression (case-insensitive non-match). | `!~*`

## Examples

### Simple filter

```http request
POST /api/v1/object/geolocation/list HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"filter": {"object": "00000000-0000-4000-a000-000000000000", "code": "default"}}
```

### Search with comparison operator

```http request
POST /api/v1/address/list HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"fields": ["description"], "search": [{"field": "apartment", "compare": "GEQ", "value": "5"}]}
```

### Complex search with grouping and OR condition

```http request
POST /api/v1/admin/session/list HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"search": [{"field":"userid","value":"00000000-0000-4000-a001-000000000001", "lstr": "("},{"field":"userid","value":"00000000-0000-4000-a001-000000000002","condition":"OR", "rstr": ")"},{"field":"created","compare":"GEQ","value":"01.01.2022"},{"field":"created","compare":"LSS","value":"31.12.2022"}]}
```

This is equivalent to the following SQL query:

```sql
SELECT *
  FROM api.session
 WHERE (userid = '00000000-0000-4000-a001-000000000001' OR userid = '00000000-0000-4000-a001-000000000002')
   AND created >= '01.01.2022'
   AND created < '31.12.2022'
 ORDER BY created DESC
 LIMIT 500
```
