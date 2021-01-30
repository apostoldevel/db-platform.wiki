Для конечных точек возвращающих данные в виде списка `/<endpoint>/list` применимо единное правило и следующее параметры:

Имя | Тип | Значение | Описание
------------ | ------------ | ------------ | ------------
fields | JSON | Массив строк | Список полей. Если не указан, вернёт все доступные поля.
search | JSON | Массив объектов | Условия для отбора данных.
filter | JSON | Объект | Фильтр для отбора данных в виде пары ключ/значение. В качестве ключа указывается имя поля. `filter` является краткой формой `search`.
reclimit | INTEGER | Число | Возвращает не больше заданного числа строк (может быть меньше, если сам запрос выдал меньшее количество строк).
recoffset | INTEGER | Число | Пропускает указанное число строк в запросе.
orderby | JSON | Массив строк | Порядок сортировки (список полей). Допустимо указание `ASC` и `DESC` (`name DESC`)

**Расшифровка параметра `search`**:

Ключ | Тип | Обязательный | Описание
------------ | ------------ | ------------ | ------------
condition | STRING | НЕТ | Условие. Может принимать только два значения `AND` (по умолчанию) или `OR`.
field | STRING | ДА | Наименование поля, к которому применяется условие.
compare | STRING | НЕТ | Сравнение. Может принимать только одно из значений: (`EQL`, `NEQ`, `LSS`, `LEQ`, `GTR`, `GEQ`, `GIN`, `AND`, `OR`, `XOR`, `NOT`, `ISN`, `INN`, `LKE`, `IKE`, `SIM`, `PSX`, `PSI`, `PSN`, `PIN`).
value | STRING | ДА/НЕТ | Искомое значение.
valarr | JSON | ДА/НЕТ | Искомые значения в виде массива. Если указан ключ `valarr`, то ключи `compare` и `value` игнорируются.

**Формат `compare`:**

Значение | Описание
------------ | ------------
EQL | Равно (по умолчанию).
NEQ | Не равно.
LSS | Меньше.
LEQ | Меньше или равно.
GTR | Больше.
GEQ | Больше или равно.
GIN | Для поиска вхождений JSON.
AND | Битовый `AND`.
OR  | Битовый `OR`.
XOR | Битовый `XOR`.
NOT | Битовый `NOT`.
ISN | `IS NULL` (если значение равно null). Ключ `value` должен быть опушен (не указан).
INN | `IS NOT NULL` (если значение не равно null). Ключ `value` должен быть опушен (не указан).
LKE | `LIKE` - Значение ключа `value` должно передаваться вместе со знаком `%` в нужном месте.
IKE | `ILIKE` - Регистр-независимый `LIKE`.
SIM | Регулярные выражения: `SIMILAR TO`
PSX | Регулярное выражение POSIX: `~`
PSI | Регулярное выражение POSIX: `~*`
PSN | Регулярное выражение POSIX: `!~`
PIN | Регулярное выражение POSIX: `!~*`

**Примеры:**

```http request
POST /api/v1/object/geolocation/list HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[сокращенно для краткости].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"filter": {"object": 2, "code": "default"}}
````

```http request
POST /api/v1/address/list HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[сокращенно для краткости].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"fields": ["description"], "search": [{"field": "apartment", "compare": "GEQ", "value": "5"}]}
````

```http request
POST /api/v1/admin/session/list HTTP/1.1
Host: localhost:8080
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[сокращенно для краткости].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"search": [{"field":"userid","compare":"EQL","value":"1004","condition":"OR", "lstr": "("},{"field":"userid","compare":"EQL","value":"1010","condition":"OR", "rstr": ")"},{"field":"created","compare":"LSS","value":"12.08.2020"},{"field":"created","compare":"GEQ","value":"11.08.2020"}]}
````
