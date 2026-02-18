<!-- Wiki page: Section 05 | Source: Отчёты.md -->

# Reports

The **Reports** subsystem.

The purpose of this subsystem is to process data stored in the system and display the results in a user-friendly format (tables, charts).

## Subsystem Structure

| Name | Class/Type | API | Description |
|------|------------|-----|-------------|
| Report Tree | [Reference](04-Workflow) | `/report/tree` | Allows hierarchical grouping of reports by various criteria. |
| Report Form | [Reference](04-Workflow) | `/report/form` | Contains information about what parameters are required to run a report. |
| Report | [Reference](04-Workflow) | `/report` | Contains information about the report itself and its form (when applicable). |
| Report Routine | [Reference](04-Workflow) | `/report/routine` | References a report and contains information about the PL/pgSQL function that generates the report files. |
| Ready Report | [Document](04-Workflow) | `/report/ready` | Contains information about the report execution progress as statuses, as well as methods for managing report execution. |
| Report File | [Object File](02-Architecture) | `/object/file` | References a ready report and contains the result of report execution. The file content can be any textual information -- for example, a finished HTML document formatted as a table, an XML/JSON file with data for building a chart, or a CSV file for further data import into external systems. |

## Five-Table Architecture

The report framework is built on five database tables:

| Table | Type | Key Columns | Description |
|-------|------|-------------|-------------|
| `db.report_tree` | Reference | `id`, `reference`, `root`, `node`, `level`, `sequence` | Section hierarchy for organizing reports into a navigable tree structure. |
| `db.report_form` | Reference | `id`, `reference`, `definition` | Input form definitions. The `definition` field holds the name of a PL/pgSQL function (prefixed `rfc_`) that generates the form field JSON. |
| `db.report` | Reference | `id`, `reference`, `tree`, `form`, `binding`, `info` | The report definition itself. Binds a report to a tree node, a form, and a workflow class (via `binding`). |
| `db.report_routine` | Reference | `id`, `reference`, `report`, `definition`, `sequence` | Generation routines. The `definition` field holds the name of a PL/pgSQL function (prefixed `rpc_`) that generates the report output. Multiple routines per report are ordered by `sequence`. |
| `db.report_ready` | Document | `id`, `document`, `report`, `form` | The generated output document. Contains the submitted form parameters as JSONB and is linked to the report definition. Output files are attached as object files. |

## Report Structure

```
Report
  +-- Tree (section hierarchy)
  +-- Form (user input definition --> rfc_* function)
  +-- Routine(s) (generation code --> rpc_* functions, ordered by sequence)
  +-- Ready (output document, inherits from Document class)
        +-- File(s) (output files attached as object files)
```

## Report Lifecycle

### 1. Definition Phase (developer/administrator)

A report is defined by creating the following chain:

1. **Report Tree** -- Create a tree node to categorize the report (e.g., "Administrative Reports", "Financial Reports").
2. **Report Form** -- Define the input form by specifying a `rfc_*` function that returns a JSON array of form fields (type, key, label, value, data, mutable, format).
3. **Report** -- Create the report record, binding it to the tree, the form, and optionally a workflow class (so the report appears in the context of specific objects).
4. **Report Routine** -- Register one or more `rpc_*` PL/pgSQL functions that will generate the output.

The convenience function `InitReport(pParent, pType, pTree, pCode, pName, pDescription)` creates the form, report, and routine in a single call.

### 2. Execution Phase (user)

1. **Build Form** (`POST /api/v1/report/form/build`) -- The user requests the form for a given report. The system invokes the `rfc_*` function, which returns a JSON array describing the input fields.

2. **Build Report** (`POST /api/v1/report/build`) -- The user submits the filled form. The system creates a **Report Ready** document (in `created` state) with the form parameters stored as JSONB.

3. **Asynchronous Generation** -- The [Report Server](03-Server-Application) (C++ process) detects the new Report Ready document, invokes the registered `rpc_*` routines in sequence order, and attaches the generated files as object files.

4. **State Transitions** -- The Report Ready document follows the standard workflow lifecycle:
   - `created` -> `enabled` (report generation started or completed)
   - `enabled` -> `disabled` (report archived)
   - Any state -> `deleted` (report removed)

5. **Retrieval** -- The user retrieves the generated files via the object file endpoints (`/object/file`). When the [File Server](03-Server-Application) module is included in the build, report files can be accessed via direct URL links.

### 3. Class Binding

A report can be bound to a workflow `class_tree` entry. The function `api.report_object(pClass)` recursively searches the class and its ancestors for bound reports, allowing reports to be inherited along the class hierarchy. For example, a report bound to the `document` class will be available for all document subclasses (client, job, etc.).

## Pre-Built Reports

The platform includes pre-built report definitions (module #25: `reports`) with shared form generators and report routines:

### Form Generators (`rfc_*`)

| Function | Purpose |
|----------|---------|
| `report.rfc_identifier_form(pForm, pParams)` | Single UUID identifier field |
| `report.rfc_import_file(pForm, pParams)` | Single file upload field (JSON format) |
| `report.rfc_import_files(pForm, pParams)` | Multiple file upload field (JSON, `multiple=true`) |
| `report.rfc_session_list(pForm, pParams)` | Session report form: group dropdown + user dropdown (cascading filter), status selector |
| `report.rfc_user_list(pForm, pParams)` | User report form: group dropdown + user dropdown (cascading filter), status selector |

All form functions support bilingual labels (Russian/English) based on `current_locale()`.

### Report Routines (`rpc_*`)

| Function | Purpose |
|----------|---------|
| `report.rpc_object_info(pReady, pForm)` | Generate an HTML table of object metadata (iterates columns via `all_tab_columns`). Builds a complete HTML page using `ReportHeadHTML()`/`ReportStyleHTML()`. |

### HTML Utilities

The report framework provides utilities for generating printable A4-formatted HTML output:

| Function | Purpose |
|----------|---------|
| `ReportStyleHTML()` | CSS for `@media print`, A4 page layout |
| `ReportHeadHTML(pTitle)` | Complete `<head>` element with charset, title, and styles |
| `ReportErrorHTML(pCode, pMessage, pContext, pLocale)` | Error page HTML |

### Data Retrieval Helpers

For populating form dropdowns, the framework provides:

| Function | Purpose |
|----------|---------|
| `GetForReportDocumentJson(pEntity, pClasses, pLimit)` | Documents as `[{value, label}]` |
| `GetForReportReferenceJson(pEntity, pClasses, pLimit)` | References as `[{value, label}]` |
| `GetForReportTypeJson(pEntity, pLimit)` | Types as `[{value, label}]` |
| `GetForReportStateJson(pClass, pLimit)` | States as `[{value, label}]` |

## API

In addition to the standard class endpoints, the following endpoints are available in the reports subsystem:

### Report Form

```http
POST /api/v1/report/form/build
```

Generates the report form.

**Request parameters:**

| Name | Type | Value | Description |
|------|------|-------|-------------|
| id | UUID | | **Required.** Report identifier. |
| params | JSON | | **Optional.** Reserved. |

**Response format:**

| Field | Type | Description |
|-------|------|-------------|
| form | UUID | Form identifier. |
| fields | JSON array | Form fields as an array of JSON objects (`field`). |

**`field` object format:**

| Field | Type | Description |
|-------|------|-------------|
| type | STRING | Field type. |
| key | STRING | Field key. |
| name | STRING | Field label. |
| value | ANYTYPE | Value (depends on type). |
| entity | STRING | Entity code. |

### Report

```http
POST /api/v1/report/build
```

Generates a report.

**Request parameters:**

| Name | Type | Value | Description |
|------|------|-------|-------------|
| id | UUID | | **Required.** Report identifier. |
| form | JSON | | **Optional.** Report form parameters as `key`:`value` pairs. |

**Important:** You do not need to send the entire report form. Only the key and value from the form fields are needed.

**Response format:**

A "Ready Report" document.

**Note:** When the [File Server](https://github.com/apostoldevel/module-FileServer) is included in the build, you can reference the ready report file via a direct URL.

## REST Routes

The report dispatcher `rest.report(pPath, pPayload)` handles 8 routes:

| Path | Purpose |
|------|---------|
| `/report/type` | Report types |
| `/report/method` | Methods for report object |
| `/report/count` | Count with search/filter |
| `/report/list` | List with search/filter/pagination |
| `/report/get` | Get single report with field projection |
| `/report/set` | Insert or update |
| `/report/add` | Create new report |
| `/report/delete` | Soft delete |

## Events

The report entity registers 9 lifecycle event handlers:

| Action | Handler | Purpose |
|--------|---------|---------|
| create | `EventReportCreate` | Report created |
| open | `EventReportOpen` | Report opened |
| edit | `EventReportEdit` | Report edited |
| save | `EventReportSave` | Report saved |
| enable | `EventReportEnable` | Report enabled |
| disable | `EventReportDisable` | Report disabled |
| delete | `EventReportDelete` | Report deleted |
| restore | `EventReportRestore` | Report restored |
| drop | `EventReportDrop` | Cascade delete: removes report_ready documents, report_routine entries, and disabled objects |
