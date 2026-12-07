# Explorance Blue REST API — Data IN / Data OUT

## 1. Overview

This Postman collection provides 32 requests for authenticating with Blue, managing datasource records, performing bulk imports, retrieving project and user information, and exporting survey responses.

Collection file: `Blue RestAPI (Data IN-Data Out).postman_collection.json` (Postman collection schema v2.1).

This guide describes the supplied collection, not the entire Blue REST API. Examples use illustrative identifiers. Confirm supported fields, limits, permissions and response schemas with your environment's API documentation.

## 2. Prerequisites

- Postman desktop or web application with connectivity to the Blue endpoints.
- A Blue environment with REST API access enabled.
- Client ID, client secret, scope, grant type, API version and Blue subdomain supplied by your integration contact.
- Appropriate permissions for the datasources and Data OUT operations being tested.
- A sandbox environment for initial validation before production use.

## 3. Import and configure the collection

1. Open Postman and select **Import**.
2. Select the supplied `.postman_collection.json` file.
3. Open **Blue RestAPI (Data IN/Data Out)** under Collections.
4. Select the collection's **Variables** tab.
5. Populate the configuration variables below with the values for your target environment. Keep generated variables empty initially.
6. Save the changes and execute **Authentication Token** before any other request.

### Collection variables

All nine variables are initially empty in the supplied file.

| Variable | Example / value | Purpose |
|---|---|---|
| `BlueSubDomain` | `example-sandbox` | Blue environment subdomain, without protocol or domain suffix |
| `BlueClientID` | Provided client ID | OAuth client identifier |
| `BlueClientSecret` | Provided securely | OAuth client secret |
| `AuthScope` | `auth` | Example OAuth scope; confirm supplied value |
| `GrantType` | `client_credentials` | OAuth grant type for machine-to-machine access |
| `APIVersion` | `v1` | Example API version; confirm supported version |
| `AuthAccessToken` | Automatically populated | Bearer access token |
| `ExportJobId` | Automatically populated | Response export job identifier |
| `ImportTransactionId` | Automatically populated | Bulk import transaction identifier, stored as text |

Use separate Postman environments or separate collection copies for sandbox and production. Note that the supplied scripts write to **collection variables**, not environment variables. Avoid defining overlapping environment variables for the three generated values unless you also adapt the scripts.

### Endpoint conventions

```text
Authentication: https://{{BlueSubDomain}}-auth.bluera.com/oauth2/token
API base URL:   https://{{BlueSubDomain}}-api-bc.bluera.com/api/{{APIVersion}}
```

In the endpoint reference below, paths are relative to the API base URL. A colon-prefixed value such as `:DataSourceID` is a request-level Postman path variable. Set its value under **Params → Path Variables**. Double-braced values refer to Postman variables. Replace sample IDs in path variables, query parameters and JSON bodies before sending requests.

## 4. Authentication

Open **Authentication Token** and select **Send**.

**Method:** `POST`  
**URL:** `https://{{BlueSubDomain}}-auth.bluera.com/oauth2/token`  
**Body:** `x-www-form-urlencoded`

| Key | Value |
|---|---|
| `client_id` | `{{BlueClientID}}` |
| `client_secret` | `{{BlueClientSecret}}` |
| `scope` | `{{AuthScope}}` |
| `grant_type` | `{{GrantType}}` |

The post-response script extracts `access_token` and saves it in `AuthAccessToken`. Subsequent API requests include:

```http
Authorization: Bearer {{AuthAccessToken}}
```

JSON write requests in the collection use `Content-Type: application/json-patch+json`. Preserve the supplied headers unless the API documentation specifies otherwise. Data OUT requests use Postman's No Auth setting with an explicit Authorization header; this is intentional in the supplied configuration.

If the token expires, execute Authentication Token again. Automatic token refresh is not implemented.

## 5. Data IN

### 5.1 Discover datasources and schemas

Start with **Get list of datasources with all fields** or **Bulk Import → Schemas → Get list of datasources schema**. Select the appropriate datasource ID and retrieve its field details. Use the exact field names, required identifiers and data formats configured for that datasource.

### 5.2 Individual records

The Users, Objects and Relations folders provide GET, PUT, PATCH and DELETE operations. Use GET to retrieve a record, PUT for add/update, PATCH for the patch operation and DELETE only when removal is intended. Confirm field requirements and update semantics in the API documentation.

Example user payload (PUT or PATCH; adapt to the datasource schema):

```json
{
  "fields": [
    {"field_name": "UserID", "field_value": "U1001"},
    {"field_name": "FirstName", "field_value": "Alex"},
    {"field_name": "LastName", "field_value": "Example"}
  ]
}
```

Example object payload:

```json
{
  "fields": [
    {"field_name": "ObjectID", "field_value": "COURSE101"},
    {"field_name": "Name", "field_value": "Introduction to Computing"}
  ]
}
```

Example relation payload:

```json
{
  "fields": [
    {"field_name": "Source", "field_value": "COURSE101"},
    {"field_name": "Target", "field_value": "U1001"}
  ]
}
```

For relation lookup, patch and deletion, supply `Source`, `Target` and `TargetType` in the path. The collection uses the literal `NULL` as an example TargetType; confirm the appropriate value for your relation.

> **Warning:** Two requests are named “Get relation datasource record”. One uses DELETE and the other GET. Use only the GET request for retrieval. Rename the DELETE request locally to avoid confusion. The supplied collection has not been modified.

### 5.3 Bulk import workflow

1. Retrieve the datasource schema and confirm the target fields.
2. Open **Bulk Import → Transaction → Register a bulk request**. Set the datasource ID in the body and send the request.
3. Verify that `ImportTransactionId` contains the returned transaction ID.
4. Open **Bulk Import → Upload → Upload data for import transaction**. Supply a block name and records in the JSON body. The path uses the saved transaction ID.
5. After successful upload, execute **Initiate the import process**.
6. Execute **Get bulk import transaction** to inspect the transaction and verify its outcome. Repeat status checks as needed according to the API documentation.
7. Use **Delete transaction** only when appropriate; do not assume deleting a transaction reverses imported records.

Register request example:

```json
{
  "datasource_id": "Data16"
}
```

Upload example — two records with two columns each:

```json
{
  "data_block_name": "course_students_001",
  "data": [
    {
      "fields": [
        {"field_name": "CourseID", "field_value": "COURSE101"},
        {"field_name": "StudentID", "field_value": "U1001"}
      ]
    },
    {
      "fields": [
        {"field_name": "CourseID", "field_value": "COURSE101"},
        {"field_name": "StudentID", "field_value": "U1002"}
      ]
    }
  ]
}
```

Each element of `data` represents one record; each element of `fields` represents one column. The bulk example uses CourseID and StudentID, whereas the individual relation example uses Source and Target. Verify the correct names against the bulk schema. Batch size, repeated upload behavior and import replacement semantics are not specified in the collection.

### 5.4 Transaction ID precision

The registration script reads the raw response text rather than parsing the numeric ID as a JavaScript Number. This prevents precision loss for IDs above `Number.MAX_SAFE_INTEGER` (9007199254740991).

```javascript
let response = pm.response.text();
let transactionId = response.match(/"transaction_id"\s*:\s*(\d+)/);
if (transactionId) {
    pm.collectionVariables.set("ImportTransactionId", transactionId[1]);
    console.log("Transaction ID:", transactionId[1]);
} else {
    console.error("Transaction ID not found.");
}
```

Keep the ID as text throughout the workflow. The supplied script expects an unquoted positive integer in the response.

## 6. Data OUT

### 6.1 Projects and users

- **GET All Projects Info:** retrieve available projects.
- **GET Project details:** set the request-level `PrjectID` path variable (spelling as supplied).
- **GET Users list:** adjust `items_per_page`, `page_number`, `user_types` and `granted_admin_access` in Params. The sample uses 100, 1, 3 and false respectively; confirm user type meanings in the API documentation.
- **GET User Count for each type:** retrieve counts grouped by user type.

### 6.2 Export survey responses

1. Execute **GET All Projects Info** and identify the required project ID.
2. Open **Export Responses → Register export jobs**. Replace `project_id` in the JSON body and review export options.
3. Send the request. The post-response script stores `export_job_id` in `ExportJobId`.
4. Execute **Get the export job with logs** to check progress. Wait until the export is ready before retrieving data.
5. Execute **Retrieve the data from the export jobs**. Adjust pagination and file selection as needed.
6. Use **Retry failed export job** if the job fails and retry is appropriate.
7. Use **Get the export job** to list jobs for the specified project; its optional `status=pending` filter is disabled by default.
8. Use **Delete the export job** only when the job is no longer needed.

### 6.3 Export registration body

The following example retains the supplied options with a placeholder project ID. Review empty filters and date values against the API documentation before execution.

```json
{
  "project_id": "YOUR_PROJECT_ID",
  "use_question_identifier": true,
  "response_type": "captions",
  "date_format": "dd/MM/yy HH:mm",
  "language": "en-US",
  "separate_subject_types_into_files": true,
  "include_administrative_statuses": true,
  "include_personalized_question": true,
  "include_question_bank_responses": true,
  "question_filters": [
    ""
  ],
  "fill_out_from_date": "",
  "fill_out_to_date": "",
  "included_demographic": [
    "all"
  ],
  "export_format": "csv",
  "csv_separator": "comma",
  "included_analytics": [
    ""
  ],
  "export_schema_type": "wide_submission_level"
}
```

The sample requests CSV output, comma separation, captions, all demographics and a wide submission-level schema. It also enables question identifiers, separate subject-type files, administrative statuses, personalized questions and question bank responses. Review these options for privacy and reporting requirements.

The collection automatically saves the job ID using:

```javascript
let response = pm.response.json();
pm.collectionVariables.set("ExportJobId", response.export_job_id);
```

### 6.4 Retrieve export data

| Query parameter | Sample | Purpose |
|---|---|---|
| `items_per_page` | `10` | Requested page size |
| `page_number` | `1` | Requested page number |
| `file_name` | `primary` | Select `primary` or `secondary` as applicable |

Increment the page number to retrieve additional pages. Confirm pagination metadata and end-of-data behavior from actual responses or the API documentation. The collection does not automate pagination or combine output files.

## 7. Complete endpoint reference

All paths below are relative to the API base URL except the authentication endpoint. Request names are preserved as supplied, including spelling and the duplicate relation request name.

### Authentication

| Request | Method | Endpoint |
|---|---|---|
| Authentication Token | `POST` | `https://{{BlueSubDomain}}-auth.bluera.com/oauth2/token` |

### Data IN

| Request | Method | Endpoint |
|---|---|---|
| Get list of datasources with all fields | `GET` | `/datasources` |
| Get datasources with all fields | `GET` | `/datasources/:DataSourceID` |

### Data IN / Individual Records / Users

| Request | Method | Endpoint |
|---|---|---|
| Get user record for given use id | `GET` | `/datasources/:DataSourceID/users/:UserID` |
| Add / update user datasource record | `PUT` | `/datasources/:DataSourceID/users` |
| Patch user datasource record for given user ID | `PATCH` | `/datasources/:DataSourceID/users/:UserID` |
| Delete user record for given use id | `DELETE` | `/datasources/:DataSourceID/users/:UserID` |

### Data IN / Individual Records / Objects

| Request | Method | Endpoint |
|---|---|---|
| Get object datasource record for given object ID | `GET` | `/datasources/:DataSourceID/objects/:ObjectID` |
| Add/update object datasource record | `PUT` | `/datasources/:DataSourceID/objects` |
| Patch object datasource record for given object ID | `PATCH` | `/datasources/:DataSourceID/objects/:ObjectID` |
| Delete object datasource record for given object ID | `DELETE` | `/datasources/:DataSourceID/objects/:ObjectID` |

### Data IN / Individual Records / Relations

| Request | Method | Endpoint |
|---|---|---|
| Get relation datasource record | `DELETE` | `/datasources/:DataSourceID/relations/:Source/:Target/:TargetType` |
| Add/update relation datasource record | `PUT` | `/datasources/:DataSourceID/relations` |
| Patch relation datasource record | `PATCH` | `/datasources/:DataSourceID/relations/:Source/:Target/:TargetType` |
| Get relation datasource record | `GET` | `/datasources/:DataSourceID/relations/:Source/:Target/:TargetType` |

### Data IN / Bulk Import / Transaction

| Request | Method | Endpoint |
|---|---|---|
| Register a bulk request | `POST` | `/datasources/bulk/transactions` |
| Get bulk import transaction | `GET` | `/datasources/bulk/transactions/:TransactionId` |
| Delete transaction | `DELETE` | `/datasources/bulk/transactions/:TransactionId` |

### Data IN / Bulk Import / Upload

| Request | Method | Endpoint |
|---|---|---|
| Upload data for import transaction | `POST` | `/datasources/bulk/:TransactionID/upload` |
| Initiate the import process | `POST` | `/datasources/bulk/:TransactionID/import` |

### Data IN / Bulk Import / Schemas

| Request | Method | Endpoint |
|---|---|---|
| Get list of datasources schema | `GET` | `/datasources/bulk/schemas` |
| Get a datasources schema with all field details | `GET` | `/datasources/bulk/schemas/:DataSourecID` |

### Data OUT

| Request | Method | Endpoint |
|---|---|---|
| GET All Projects Info | `GET` | `/dataout/projects` |
| GET Project details | `GET` | `/dataout/projects/:PrjectID` |
| GET Users list | `GET` | `/dataout/users?items_per_page=100&page_number=1&user_types=3&granted_admin_access=false` |
| GET User Count for each type | `GET` | `/dataout/users/count` |

### Data OUT / Export Responses

| Request | Method | Endpoint |
|---|---|---|
| Register export jobs | `POST` | `/dataout/response-export-jobs` |
| Retrieve the data from the export jobs | `GET` | `/dataout/response-export-jobs/:ExportJobId/data?items_per_page=10&page_number=1&file_name=primary` |
| Retry failed export job | `POST` | `/dataout/response-export-jobs/:ExportJobId/retry` |
| Get the export job | `GET` | `/dataout/response-export-jobs?project_id=<project-id>` |
| Delete the export job | `DELETE` | `/dataout/response-export-jobs?export_job_id={{ExportJobId}}` |
| Get the export job with logs | `GET` | `/dataout/response-export-jobs/:ExportJobId/status` |

## 8. Troubleshooting

The following are general troubleshooting suggestions, not verified Blue-specific response codes.

| Symptom | Recommended check |
|---|---|
| Authentication fails | Verify client credentials, scope, grant type and authentication hostname. |
| 401 Unauthorized | Obtain a fresh token; check the Authorization header and variable scope. |
| 403 Forbidden | Confirm API client permissions for the operation. |
| 404 Not Found | Check API version, environment, path and record identifiers. |
| 400 Bad Request | Check JSON syntax, required fields, field names, types and query parameters. |
| Incorrect transaction ID | Verify the raw response and ensure the ID is stored as text. |
| Export data unavailable | Check job status and logs, project ID, pagination and file selection. |
| Unexpected or stale job ID | Clear the generated variable and register a new job or transaction; verify the response before continuing. |
| 429 or 5xx response | Review API guidance and retry policies; do not blindly repeat write requests. |

## 9. Security and operational recommendations

- Validate all operations in sandbox before moving to production.
- Do not run the entire collection indiscriminately: it contains DELETE and write requests.
- Keep client secrets and access tokens private. Prefer local secret storage or Postman Vault with appropriate configuration; never commit credentials to source control.
- Review exported collection files for credentials, tokens, personal information and environment-specific IDs before sharing. The original collection includes sample record data; this README uses fictional examples instead.
- Clear generated IDs when changing environments or starting independent jobs. The collection stores only one active ID of each type.
- Verify HTTP status and response content before proceeding. Existing scripts do not comprehensively validate success or clear stale variables after failures.
- Treat exported responses and demographics as potentially sensitive information and apply your organization's access and retention policies.
- Do not assume retries of imports or writes are idempotent.

## 10. Scope and validation

This README was prepared from the supplied Postman collection. No live API calls were made, and the original collection was not changed. The collection contains no saved response examples. Exact status values, field requirements, maximum page and batch sizes, error schemas and transaction lifecycle rules must be confirmed against the applicable Blue API documentation or with your Explorance integration contact.
