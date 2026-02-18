<!-- Wiki page: Section 48 | Source: Конечные-точки-классов.md + Класс:-Адрес-(address).md + Класс:-Задание-(job).md + Класс:-Клиент-(client).md + Класс:-Сообщение-(message).md + Класс:-Устройство-(device).md -->

# Class Endpoints

All non-abstract object classes share a common set of endpoints. Each concrete class from the [object class tree](Architecture) exposes the same pattern of actions, along with class-specific parameters and response fields documented below.

## Generic Class API

```http request
POST /api/v1/<class>/<action>
```

Where `<class>` is a non-abstract class from the object class tree, and `<action>` is one of:

- `type` (_Type_)
- `method` (_Method_)
- `count` (_Count_)
- `set` (_Set_ -- _Add_ or _Edit_)
- `get` (_Get_)
- `list` (_List_)

### Type

```http request
POST /api/v1/<class>/type
```
Returns information about the object type.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

### Method

```http request
POST /api/v1/<class>/method
```
Returns the methods available for an object.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.

### Count

```http request
POST /api/v1/<class>/count
```
Returns the number of objects, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

### Set

```http request
POST /api/v1/<class>/set
```
Set (create or update) object data.

Class-specific parameters are documented in each class section below.

**NOTE**: If the `id` key is not specified or is `null`, the action is treated as _Add_; otherwise it is treated as _Edit_.

**NOTE**: Omitted keys are treated as `null`.

**NOTE**: For the _Edit_ action, you do not need to send all keys -- only those that need to be changed.

**NOTE**: The response will contain the data returned by the [Get](#get) action.

### Get

```http request
POST /api/v1/<class>/get
```
Retrieve object data.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.
fields | JSON array |  | **Optional**. JSON array of field names to return. If omitted, the request returns all fields.

**NOTE**: The response format is unique to each class and is documented in the corresponding class section below.

### List

```http request
POST /api/v1/<class>/list
```
Retrieve object data as a list, with optional data filtering.

**Request parameters:**
[Common list request parameters](List-Request-Parameters)

---

## Class: Address

```http request
POST /api/v1/address/[ type | method | count | set | get | list ]
```

The Address class stores postal address records with [KLADR](https://ru.wikipedia.org/wiki/КЛАДР) code integration.

### Request Parameters (Set)

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Object identifier.
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Optional**. Type code.
code | STRING |  | **Recommended**. KLADR code: CC SS RRR CCC TTT SSSS. Where: CC = country code; SS = federal subject code; RRR = district code; CCC = city code; TTT = settlement code; SSSS = street code.
index | STRING |  | **Recommended**. Postal code (ZIP).
country | STRING |  | **Recommended**. Country.
region | STRING |  | **Recommended**. Region.
district | STRING |  | **Recommended**. District.
city | STRING |  | **Recommended**. City.
settlement | STRING |  | **Recommended**. Settlement.
street | STRING |  | **Recommended**. Street.
house | STRING |  | **Recommended**. House number.
building | STRING |  | **Recommended**. Building.
structure | STRING |  | **Recommended**. Structure.
apartment | STRING |  | **Recommended**. Apartment.
address | STRING |  | **Recommended**. Full address as a string.

### Response Format

Field | Type | Description
------------ | ------------ | ------------
code | STRING | KLADR code (CC SS RRR CCC TTT SSSS).
index | STRING | Postal code (ZIP).
country | STRING | Country.
region | STRING | Region.
district | STRING | District.
city | STRING | City.
settlement | STRING | Settlement.
street | STRING | Street.
house | STRING | House number.
building | STRING | Building.
structure | STRING | Structure.
apartment | STRING | Apartment.
address | STRING | Full address.

**KLADR `code` breakdown:**

|  CC   |   SS   |   RRR   |   CCC   |    TTT   |    SSSS   |
| :---: | :----: | :-----: | :-----: | :------: |  :------: |
| Country code | Federal subject code | District code | City code | Settlement code | Street code |

### Address as String

```http request
POST /api/v1/address/get/string
```
Returns the address as a single formatted string.

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required**. Object identifier.

---

## Class: Job

```http request
POST /api/v1/job/[ type | method | count | set | get | list ]
```

The Job class belongs to the [Task Scheduler](https://github.com/apostoldevel/process-TaskScheduler) subsystem. Jobs associate a scheduler with a program to create scheduled or recurring tasks.

### Request Parameters (Set)

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Object identifier.
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Required**. Type code.
scheduler | UUID |  | **Required**. Scheduler identifier.
program | UUID |  | **Required**. Program identifier.
dateRun | TIMESTAMP |  | **Optional**. Run date.
code | STRING |  | **Optional**. Code.
label | STRING |  | **Optional**. Label.
description | STRING |  | **Optional**. Description.

### Response Format

Field | Type | Description
------------ | ------------ | ------------
scheduler | UUID | Scheduler identifier.
schedulercode | STRING | Scheduler code.
schedulername | STRING | Scheduler name.
datestart | TIMESTAMP | Start date.
datestop | TIMESTAMP | Stop date.
period | INTERVAL | Period for recurring tasks.
daterun | TIMESTAMP | Run date.
program | UUID | Program identifier.
programcode | STRING | Program code.
programname | STRING | Program name.

---

## Class: Client

```http request
POST /api/v1/client/[ type | method | count | set | get | list ]
```

The Client class represents a customer or user entity. A client can optionally be linked to a user account, allowing the same person to have both an authentication identity and a business-level client record.

### Request Parameters (Set)

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Object identifier.
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Optional**. Type code.
code | STRING |  | **Recommended**. Tax ID (for legal entities) or username (login).
userid | UUID |  | **Optional**. Client user account identifier. If set to `0`, a new user account is created automatically.
name | JSON |  | **Recommended**. Company name or full personal name (see format below).
phone | JSON |  | **Optional**. Phone directory.
email | JSON |  | **Optional**. Email addresses.
info | JSON |  | **Optional**. Additional information.
description | STRING |  | **Optional**. Description.

**`name` format:**

Key | Type | Description
------------ | ------------ | ------------
name | STRING | **Recommended**. Full company name or full personal name as a single string.
short | STRING | **Recommended**. Short company name.
first | STRING | **Recommended**. First name.
last | STRING | **Recommended**. Last name.
middle | STRING | **Recommended**. Middle name (patronymic).

The `phone`, `email`, and `info` fields accept arbitrary JSON format.

### Response Format

Field | Type | Description
------------ | ------------ | ------------
code | STRING | Client code.
userId | UUID | Client user account identifier.
fullname | STRING | Full company name or personal name.
shortname | STRING | Short company name.
lastname | STRING | Last name.
firstname | STRING | First name.
middlename | STRING | Middle name (patronymic).
phone | JSON | Phone directory.
email | JSON | Email addresses.
info | JSON | Additional information.
locale | UUID | Locale identifier.
localecode | STRING | Locale code.
localename | STRING | Locale name.

---

## Class: Message

```http request
POST /api/v1/message/[ type | method | count | set | get | list ]
```

The Message class belongs to the [Message Server](https://github.com/apostoldevel/process-MessageServer) subsystem. Messages represent outbound notifications sent through various delivery agents (email, SMS, push, etc.).

### Request Parameters (Set)

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Object identifier.
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Required**. Type code.
agent | UUID |  | **Optional**. Delivery agent.
profile | STRING |  | **Required**. Sender profile.
address | STRING |  | **Required**. Recipient address.
subject | STRING |  | **Required**. Subject line.
content | STRING |  | **Required**. Message body content.
description | STRING |  | **Optional**. Description.

### Response Format

Field | Type | Description
------------ | ------------ | ------------
agent | UUID | Agent identifier.
code | STRING | Code.
profile | STRING | Sender profile.
address | STRING | Recipient address.
subject | STRING | Subject line.
content | STRING | Message body content.

---

## Class: Device

```http request
POST /api/v1/device/[ type | method | count | set | get | list | init ]
```

The Device class belongs to the [Stream Server](https://github.com/apostoldevel/process-StreamServer) subsystem. Devices represent physical or virtual hardware endpoints (GPS trackers, mobile phones, IoT sensors, etc.) linked to a client.

### Request Parameters (Set)

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
id | UUID |  | **Required** for _Edit_ action. Object identifier.
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Required**. Type code.
model | UUID |  | **Required**. Device model.
client | UUID |  | **Required**. Client identifier.
identity | STRING |  | **Desired**. String identifier of the device.
version | STRING |  | **Optional**. Version.
serial | STRING |  | **Desired**. Serial number.
address | STRING |  | **Optional**. Network address.
iccid | STRING |  | **Optional**. Integrated Circuit Card Identifier (ICCID) -- unique SIM card serial number.
imsi | STRING |  | **Optional**. International Mobile Subscriber Identity (IMSI) -- unique mobile subscriber identifier.
label | STRING |  | **Optional**. Label.
description | STRING |  | **Optional**. Description.

### Response Format

Field | Type | Description
------------ | ------------ | ------------
model | UUID | Model identifier.
client | UUID | Client identifier.
identity | STRING | String identifier.
version | STRING | Version.
serial | STRING | Serial number.
address | STRING | Network address.
iccid | STRING | Integrated Circuit Card Identifier (ICCID) -- unique SIM card serial number.
imsi | STRING | International Mobile Subscriber Identity (IMSI) -- unique mobile subscriber identifier.

### Init (FCM Registration)

```http request
POST /api/v1/device/init
```
Links a device to a mobile application for sending push notifications via [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging).

**Request parameters:**

Name | Type | Value | Description
------------ | ------------ | ------------ |------------
parent | UUID |  | **Optional**. Parent object identifier.
type | STRING |  | **Optional**. Type code.
model | STRING |  | **Optional**. Device model code from the model directory.
client | UUID |  | **Required**. Client identifier.
identity | STRING |  | **Variant**. String identifier of the device. Required if serial number is not specified.
version | STRING |  | **Optional**. Version.
serial | STRING |  | **Variant**. Serial number. Required if device identity is not specified.
address | STRING |  | **Required**. Network address. For FCM, this is the registration token.
iccid | STRING |  | **Optional**. Integrated Circuit Card Identifier (ICCID) -- unique SIM card serial number.
imsi | STRING |  | **Optional**. International Mobile Subscriber Identity (IMSI) -- unique mobile subscriber identifier.
label | STRING |  | **Optional**. Label.
description | STRING |  | **Optional**. Description.

**Example:**

```http request
POST /api/v1/device/init HTTP/1.1
Host: localhost:8080
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.[truncated for brevity].NorYsi-Ht826HUFCEArVZ60_dEUmYiJYXubnTyweIMg

{"client": "d4ffc046-8744-42d4-8681-a716a286fdbf", "serial": "5473ea9064ca1635", "address": "fswEDpi8SZujdHCDbHaA5B:APA91bH35tNgAiKMBLMjBn29oro7Hf_d[truncated for brevity]-Q0x963EMpF-"}
```
