<!-- Wiki page: Section 61 | New section -->

# Database Tables

Complete reference of all tables provided by the platform, organized by module. Every table resides in the `db` schema (or in a module-specific schema where noted). All tables use UUID primary keys generated via `gen_kernel_uuid()` unless otherwise specified.

## kernel (Module #1)

The kernel module itself does not create tables in the `db` schema. It creates the schemas, users, custom types, and utility functions that all other modules depend on.

## oauth2 (Module #2)

OAuth 2.0 client/audience infrastructure. Tables live in the `oauth2` schema (not `db`).

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `oauth2.provider` | serial | `type char` (I=internal/E=external), `code text` | OAuth 2.0 providers |
| `oauth2.application` | serial | `type char` (S=service/W=web/N=native), `code text` | Application types |
| `oauth2.issuer` | serial | `provider int FK`, `code text` | Token issuers |
| `oauth2.algorithm` | serial | `code text` (HS256, etc.), `name text` | Hashing algorithms |
| `oauth2.audience` | serial | `provider int FK`, `application int FK`, `algorithm int`, `code text`, `secret text` | OAuth 2.0 clients (audiences) |

## locale (Module #3)

Manages application locales (languages) using ISO 639-1 codes. Seeded with 5 languages: en, ru, de, fr, it.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.locale` | uuid | `code text UNIQUE` (ISO 639-1), `name text` | Language locales |

## admin (Module #4)

User management, authentication, authorization, sessions, and access control. The largest module by table count.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.scope` | uuid | `code text UNIQUE`, `name text` | Database visibility scopes |
| `db.scope_alias` | composite | PK(`scope uuid`, `code text`) | Scope aliases |
| `db.area_type` | uuid | `code text UNIQUE` | Area type classification (root/system/guest/all/default/main/subsidiary/mobile) |
| `db.area` | uuid | `parent uuid FK(self)`, `type uuid FK`, `scope uuid FK`, `code text`, `level int` | Document visibility areas (hierarchical tree) |
| `db.interface` | uuid | `code text`, `name text` | UI workplaces/interfaces |
| `db.user` | uuid | `type char` (G=group/U=user), `username text`, `secret bytea`, `hash text`, `status bit(4)` | Users and groups |
| `db.profile` | composite | PK(`userid uuid`, `scope uuid`), `family_name`, `given_name`, `locale uuid FK`, `area uuid FK`, `state bit(3)` | User profile (per scope) |
| `db.member_group` | composite | PK(`userid uuid`, `member uuid`) | Group membership |
| `db.member_area` | composite | PK(`area uuid`, `member uuid`) | Area membership |
| `db.member_interface` | composite | PK(`interface uuid`, `member uuid`) | Interface membership |
| `db.recovery_ticket` | uuid | `userId uuid`, `securityAnswer text`, 1-hour validity | Password recovery tickets |
| `db.auth` | composite | PK(`userId uuid`, `audience int`), `code text` | External auth records (external user IDs) |
| `db.iptable` | serial | `type char` (A=allow/D=deny), `userid uuid FK`, `addr inet`, `range int` | IP whitelist/blacklist |
| `db.oauth2` | bigserial | `audience int FK`, `scopes text[]`, `access_type text`, `redirect_uri text` | OAuth 2.0 authorization parameters |
| `db.token_header` | bigserial | `oauth2 bigint FK`, `session varchar(40)`, `salt text`, `agent text`, `host inet` | Token headers |
| `db.token` | bigserial | `header bigint FK`, `type char` (C=code/A=access/R=refresh/I=id), `token text`, `hash varchar(40)` | Authentication tokens |
| `db.session` | varchar(40) | `oauth2 bigint FK`, `token bigint FK`, `suid uuid FK`, `userid uuid FK`, `locale/area/interface/scope uuid FKs` | Active sessions |
| `db.acl` | uuid | `deny bit varying`, `allow bit varying`, `mask bit varying` (14-bit) | Access control list |

**User status bits:** `B'0001'` = open, `B'0010'` = active, `B'0100'` = locked, `B'1000'` = expired.

**ACL mask (14-bit, MSB to LSB):** `s L l E I D U C p d u c o i` -- substitute user, unlock, lock, exclude from group, include in group, delete group, update group, create group, set password, delete user, update user, create user, logout, login.

## http (Module #5)

HTTP request/response queue. Tables live in the `http` schema.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `http.log` | bigserial | `method text`, `path text`, `headers jsonb`, `params jsonb`, `body jsonb` | Inbound HTTP request log |
| `http.request` | uuid | `state int` (0=created/1=executing/2=done/3=failed), `method text`, `resource text` (URL), `done/fail text` (callbacks) | Outbound HTTP request queue |
| `http.response` | uuid | `request uuid FK`, `status int`, `headers jsonb`, `content bytea` | HTTP responses |

## resource (Module #6)

Hierarchical, locale-aware content/resource management.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.resource` | uuid | `root uuid FK(self)`, `node uuid FK(self)` (parent), `type text` (MIME) | Resource tree nodes |
| `db.resource_data` | composite | PK(`resource uuid`, `locale uuid`), `name text`, `description text`, `data text` | Locale-specific content |

## registry (Module #8)

Hierarchical key-value configuration. Tables live in the `registry` schema.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `registry.key` | uuid | `root uuid FK(self)`, `parent uuid FK(self)`, `key text`; UNIQUE(`root`, `parent`, `key`) | Key hierarchy (backslash-delimited paths) |
| `registry.value` | uuid | `key uuid FK`, `vname text`, `vtype int` (0=integer/1=numeric/2=datetime/3=string/4=boolean) | Typed values (one column per type) |

## log (Module #9)

Event logging system.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.log` | bigserial | `type char` (M=message/W=warning/E=error/D=debug), `datetime timestamptz`, `username text`, `session char(40)`, `event text`, `category text`, `object uuid` | Event log entries |

## api (Module #10)

REST API infrastructure: path hierarchy, endpoint registration, route dispatching, and request logging.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.path` | uuid | `root uuid FK(self)`, `parent uuid FK(self)`, `name text`, `level int` | API path hierarchy (tree) |
| `db.endpoint` | uuid | `definition text` (PL/pgSQL function body) | Endpoint definitions |
| `db.route` | composite | PK(`method text`, `path uuid`, `endpoint uuid`); method in {GET,POST,PUT,DELETE} | Route-to-endpoint mapping |
| `db.api_log` | bigserial | `session char(40)`, `path text`, `nonce double`, `signature text`, `json jsonb` | API request/response log |

## replication (Module #11)

Data replication between database instances. Tables live in the `replication` schema.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `replication.log` | bigserial | `action char` (I/U/D), `schema text`, `name text` (table), `key jsonb`, `data jsonb`, `source text` | Change audit log |
| `replication.relay` | composite | PK(`source text`, `id bigint`), `state int` (0=pending/1=success/2=error) | Relay queue for remote application |
| `replication.list` | composite | PK(`schema text`, `name text`), `updated timestamptz` | Replicated tables configuration |
| `replication.pkey` | composite | PK(`schema text`, `name text`, `field text`) | Primary key metadata for replicated tables |

## kladr (Module #16)

Russian Federation address classifier (KLADR).

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.kladr` | varchar(13) | `name text`, `socr text`, `index text` | KLADR address classifiers |
| `db.street` | varchar(17) | `name text`, `socr text`, `index text` | Street classifiers |
| `db.address_tree` | serial | `parent int FK(self)`, `code varchar(17) UNIQUE`, `name text`, `level int` | Hierarchical address tree |

## file (Module #17)

File system abstraction with UNIX-like permissions and S3 integration.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.file` | uuid | `root/parent/link uuid FK(self)`, `owner uuid FK`, `type char` (`-`=file/`d`=directory/`l`=link/`s`=storage), `mask bit(9)` (rwx user/group/other), `path text`, `name text` | File/directory/link/storage entries |

## workflow (Module #15)

State machine engine. 10 core tables plus 10 companion `_text` tables for internationalization.

### Core Tables

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.entity` | uuid | `code text UNIQUE` | Business entities (object, message, job, etc.) |
| `db.class_tree` | uuid | `parent uuid FK(self)`, `entity uuid FK`, `code text UNIQUE`, `abstract bool` | Class hierarchy (inheritance tree) |
| `db.acu` | composite | PK(`class uuid`, `userid uuid`), `deny/allow/mask bit(5)` -- bits: `{a,c,s,u,d}` | Class-user access control |
| `db.type` | uuid | `class uuid FK`, `code text`; UNIQUE(`class`, `code`) | Object types per class |
| `db.state_type` | uuid | `code text UNIQUE` (created/enabled/disabled/deleted) | State type catalog (4 values) |
| `db.state` | uuid | `class uuid FK`, `type uuid FK`, `code text`; UNIQUE(`class`, `code`) | States per class |
| `db.action` | uuid | `code text UNIQUE` | Action catalog (54 seed values) |
| `db.method` | uuid | `class uuid FK`, `state uuid FK` (NULL=global), `action uuid FK`, `code text`; UNIQUE(`class`, `code`) | Methods (class+state+action binding) |
| `db.amu` | composite | PK(`method uuid`, `userid uuid`), `deny/allow/mask bit(3)` -- bits: `{x,v,e}` | Method-user access control |
| `db.transition` | uuid | `state uuid FK` (current, NULL=any), `method uuid FK UNIQUE`, `newState uuid FK` | State transitions |
| `db.event_type` | uuid | `code text UNIQUE` (parent/event/plpgsql) | Event type catalog (3 values) |
| `db.event` | uuid | `class uuid FK`, `type uuid FK`, `action uuid FK`, `text text` (function name or inline code), `sequence int` | Events per class+action |
| `db.priority` | uuid | `code text UNIQUE` | Priority levels (low/medium/high/critical) |

### Internationalization Tables

Each core table (except `acu`, `amu`, `transition`) has a companion `_text` table with PK(`entity_id`, `locale uuid FK`) providing localized `name`, `label`, and/or `description`:

`db.entity_text`, `db.class_text`, `db.type_text`, `db.state_type_text`, `db.state_text`, `db.action_text`, `db.method_text`, `db.event_type_text`, `db.event_text`, `db.priority_text`.

## entity/object (Module #18 -- Core)

The foundational object module. Every business entity ultimately inherits from `object`.

### Core Object Tables

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.object` | uuid | `parent uuid FK(self)`, `scope uuid FK`, `entity/class/type/state_type/state uuid FK`, `owner uuid FK`, `suid uuid FK` | Central object table |
| `db.object_text` | composite | PK(`object uuid`, `locale uuid`), `label text`, `text text`, `searchable_en/searchable_ru tsvector` (GIN indexed) | Localized object text with full-text search vectors |

### Object Access Control Tables

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.aom` | uuid | `object uuid`, 9-bit mask (user/group/other x select/update/delete) | Object access mask (UNIX-style defaults) |
| `db.aou` | composite | PK(`object uuid`, `userid uuid`), `deny/allow/mask bit(3)` | Object-user access (per-object permissions) |
| `db.oma` | composite | PK(`object uuid`, `method uuid`, `userid uuid`), 3-bit mask: `{x,v,e}` | Object-method-user access |

### Object State and Execution Tables

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.object_state` | uuid | `object uuid FK`, `state uuid FK`, `validFromDate/validToDate timestamptz` | Temporal state history |
| `db.method_stack` | composite | PK(`object uuid`, `method uuid`), `result jsonb` | Method execution context (result accumulation) |

### Object Relationship Tables

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.object_group` | uuid | `owner uuid FK`, `code text`, `name text` | Named object groups per owner |
| `db.object_group_member` | composite | PK(`gid uuid`, `object uuid`) | Group membership |
| `db.object_link` | uuid | `object uuid FK`, `linked uuid FK`, `key text`, temporal validity | Object-to-object relationships |
| `db.object_reference` | uuid | `object uuid FK`, `key text`, `reference text`, temporal validity | External string references |

### Object Attachment Tables

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.object_file` | composite | PK(`object uuid`, `file uuid`), `updated timestamptz` | File attachments |
| `db.object_data` | composite | PK(`object uuid`, `type text`, `code text`), `data text` | Arbitrary data (text/JSON/XML/Base64) |
| `db.object_coordinates` | uuid | `object uuid FK`, `code text`, `latitude/longitude numeric`, `accuracy numeric`, temporal validity | Geolocation data |

## entity/object/reference (Module #18 -- Reference)

Abstract reference (catalog) class extending `object`. Adds scope-unique `code` and localized `name`/`description`.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.reference` | uuid | `object uuid FK`, `scope/entity/class/type uuid FK`, `code text`; UNIQUE(`scope`, `entity`, `code`) | Base reference catalog entry |
| `db.reference_text` | composite | PK(`reference uuid`, `locale uuid`), `name text`, `description text` | Localized reference name/description |

### Reference Sub-Entity Tables

Each sub-entity has a table with `id uuid PK/FK(reference)` plus specialized columns:

| Table | Extra Columns | Description |
|-------|---------------|-------------|
| `db.agent` | `vendor uuid FK` | Message delivery channels (system/api/email/stream) |
| `db.form` | _(none)_ | Dynamic forms |
| `db.form_field` | PK(`form`, `key`), `type`, `label`, `format`, `value`, `data jsonb`, `mutable bool`, `sequence int` | Form field definitions (child table, not a workflow entity) |
| `db.program` | `body text` | PL/pgSQL stored programs |
| `db.scheduler` | `period interval`, `dateStart timestamptz`, `dateStop timestamptz` | Periodic job schedulers |
| `db.vendor` | _(none)_ | Suppliers/manufacturers |
| `db.version` | _(none)_ | API versions |

## entity/object/document (Module #18 -- Document)

Abstract document class extending `object`. Adds priority, area (organizational unit), and localized description.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.document` | uuid | `object uuid FK`, `entity/class/type uuid FK`, `priority uuid FK`, `area uuid FK`, `scope uuid FK` | Document specialization |
| `db.document_text` | composite | PK(`document uuid`, `locale uuid`), `description text` | Localized document description |

### Document Sub-Entity Tables

| Table | Extra Columns | Description |
|-------|---------------|-------------|
| `db.job` | `document uuid FK(CASCADE)`, `scope uuid FK`, `code text`, `scheduler uuid FK`, `program uuid FK`, `dateRun timestamptz` | Scheduled tasks (periodic/disposable) |
| `db.message` | `document uuid FK(CASCADE)`, `agent uuid FK`, `code text UNIQUE`, `profile text`, `address text`, `subject text`, `content text` | Messages with delivery info (inbox/outbox share this table) |

## notice (Module #19)

User notification/alert system.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.notice` | uuid | `userid uuid FK`, `object uuid FK(optional)`, `text text`, `category text`, `status int` (0-4) | User notices/alerts |

**Status codes:** 0 = created, 1 = delivered, 2 = read, 3 = accepted, 4 = refused.

## comment (Module #20)

Hierarchical threaded comment system for objects.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.comment` | uuid | `parent uuid FK(self)`, `object uuid FK`, `owner uuid FK`, `priority int`, `text text`, `data jsonb` | Threaded comments on objects |

## notification (Module #21)

Event audit trail for state transitions.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.notification` | uuid | `entity/class/action/method/state_old/state_new/object/userid uuid FK`, `datetime timestamptz` | State transition audit entries (all FKs are ON DELETE CASCADE) |

## verification (Module #22)

Code-based email and phone verification.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.verification_code` | uuid | `userid uuid FK`, `type char` (`M`=email/`P`=phone), `code text`, `used timestamptz`, `validFromDate/validToDate timestamptz` | Time-bounded verification codes |

**Type behavior:** `M` (email) = UUID code with 1-day validity. `P` (phone) = 6-digit random number with 5-minute validity.

## observer (Module #23)

Pub/sub event system.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.publisher` | text (code) | `name text`, `description text` | Publisher registry (6 predefined: notify, notice, message, replication, log, geo) |
| `db.listener` | composite | `publisher text FK`, `session varchar FK`, `identity text`, `filter jsonb`, `params jsonb` | Listener subscriptions |

## report (Module #24)

Report definition and generation framework.

| Table | PK Type | Key Columns | Description |
|-------|---------|-------------|-------------|
| `db.report` | uuid | `reference uuid FK`, `tree uuid FK`, `form uuid FK`, `binding uuid FK(class_tree)`, `info jsonb` | Report definitions |
| `db.report_tree` | uuid | `reference uuid FK`, `root/node uuid FK(self)`, `level int`, `sequence int` | Report section hierarchy |
| `db.report_form` | uuid | `reference uuid FK`, `definition text` (form generator function name) | Input form definitions |
| `db.report_routine` | uuid | `reference uuid FK`, `report uuid FK`, `definition text`, `sequence int` | Generation routines (ordered) |
| `db.report_ready` | uuid | `document uuid FK`, `report uuid FK`, `form jsonb` | Generated report outputs |

## Summary

| Module | Schema | Table Count | Notes |
|--------|--------|-------------|-------|
| oauth2 | `oauth2` | 5 | OAuth 2.0 infrastructure |
| locale | `db` | 1 | ISO 639-1 languages |
| admin | `db` | 18 | Users, sessions, tokens, ACL |
| http | `http` | 3 | HTTP request/response queue |
| resource | `db` | 2 | Locale-aware content tree |
| registry | `registry` | 2 | Key-value configuration |
| log | `db` | 1 | Event logging |
| api | `db` | 4 | Path/endpoint/route/API log |
| replication | `replication` | 4 | Multi-instance sync |
| kladr | `db` | 3 | Russian address classifier |
| file | `db` | 1 | File system abstraction |
| workflow | `db` | 23 | State machine (10 core + 10 i18n + 3 access) |
| entity/object | `db` | 14 | Core object tables |
| entity/reference | `db` | 9 | Reference base + 7 sub-entities |
| entity/document | `db` | 4 | Document base + job + message |
| notice | `db` | 1 | User alerts |
| comment | `db` | 1 | Threaded comments |
| notification | `db` | 1 | State transition audit |
| verification | `db` | 1 | Verification codes |
| observer | `db` | 2 | Pub/sub |
| report | `db` | 5 | Report framework |
| **Total** | | **~105** | |
