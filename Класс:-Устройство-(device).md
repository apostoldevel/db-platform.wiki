Класс подсистемы [Потоковый сервер (Streaming server)](https://github.com/apostoldevel/process-StreamServer).

## API

```http request
POST /api/v1/device/[ type | method | count | set | get | list | init ]
```
[Общие конечные точки](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2)

### Параметры запроса

* Параметры запроса для действия [_установить_](https://github.com/apostoldevel/db-platform/wiki/%D0%9A%D0%BE%D0%BD%D0%B5%D1%87%D0%BD%D1%8B%D0%B5-%D1%82%D0%BE%D1%87%D0%BA%D0%B8-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2#%D0%94%D0%B5%D0%B9%D1%81%D1%82%D0%B2%D0%B8%D0%B5-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%B8%D1%82%D1%8C).

Имя | Тип | Значение | Описание
------------ | ------------ | ------------ |------------
id | UUID |  | **Обязательный** для действия _изменить_. Идентификатор объекта.
parent | UUID |  | **Необязательный**. Идентификатор объекта родителя.
type | STRING |  | **Обязательный**. Код типа.
model | UUID |  | **Обязательный**. Модель.
client | UUID |  | **Обязательный**. Клиент.
identity | STRING |  | **Желательный**. Строковый идентификатор устройства.
version | STRING |  | **Необязательный**. Версия.
serial | STRING |  | **Желательный**. Серийный номер.
address | STRING |  | **Необязательный**. Сетевой адрес.
iccid | STRING |  | **Необязательный**. Integrated circuit card identifier (ICCID) — уникальный серийный номер SIM-карты.
imsi | STRING |  | **Необязательный**. International Mobile Subscriber Identity (IMSI) — международный идентификатор мобильного абонента (индивидуальный номер абонента).
label | STRING |  | **Необязательный**. Метка.
description | STRING |  | **Необязательный**. Описание.

### Формат ответа

Поле | Тип | Описание
------------ | ------------ | ------------
model | UUID | Идентификатор модели.
client | UUID | Идентификатор клиента.
identity | STRING | Строковый идентификатор.
version | STRING | Версия.
serial | STRING | Серийный номер.
address | STRING | Сетевой адрес.
iccid | STRING | Integrated circuit card identifier (ICCID) — уникальный серийный номер SIM-карты.
imsi | STRING | International Mobile Subscriber Identity (IMSI) — международный идентификатор мобильного абонента (индивидуальный номер абонента).

### Инициализация

```http request
POST /api/v1/device/init
```
Связывает устройство с мобильный приложением для отправки Push сообщений через [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging).

**Параметры запроса:**

Имя | Тип | Значение | Описание
------------ | ------------ | ------------ |------------
parent | UUID |  | **Необязательный**. Идентификатор объекта родителя.
type | STRING |  | **Необязательный**. Код типа.
model | STRING |  | **Необязательный**. Код модели устройства из справочника моделей.
client | UUID |  | **Обязательный**. Клиент.
identity | STRING |  | **Вариативный**. Строковый идентификатор устройства. Обязательный если не указан серийный номер.
version | STRING |  | **Необязательный**. Версия.
serial | STRING |  | **Вариативный**. Серийный номер. Обязательный если не указан идентификатор устройства.
address | STRING |  | **Обязательный**. Сетевой адрес. Для FCM - это токен регистрации.
iccid | STRING |  | **Необязательный**. Integrated circuit card identifier (ICCID) — уникальный серийный номер SIM-карты.
imsi | STRING |  | **Необязательный**. International Mobile Subscriber Identity (IMSI) — международный идентификатор мобильного абонента (индивидуальный номер абонента).
label | STRING |  | **Необязательный**. Метка.
description | STRING |  | **Необязательный**. Описание.

## Пример

```http request
POST /api/v1/device/init HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[сокращено для краткости].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"client": "d4ffc046-8744-42d4-8681-a716a286fdbf", "serial": "5473ea9064ca1635", "address": "fswEDpi8SZujdHCDbHaA5B:APA91bH35tNgAiKMBLMjBn29oro7Hf_d[сокращено для краткости]-Q0x963EMpF-"}
```