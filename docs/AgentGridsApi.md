# AgentGridsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkDeleteAgentGridRows**](#bulkdeleteagentgridrows) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk-delete | Bulk-delete rows|
|[**createAgentGrid**](#createagentgrid) | **POST** /v2/agent_grids/ | Create a Flow Table|
|[**deleteAgentGrid**](#deleteagentgrid) | **DELETE** /v2/agent_grids/{agent_grid_id} | Delete a Flow Table|
|[**deleteAgentGridRow**](#deleteagentgridrow) | **DELETE** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Delete a row|
|[**getAgentGrid**](#getagentgrid) | **GET** /v2/agent_grids/{agent_grid_id} | Get a Flow Table|
|[**getAgentGridCsvExportStatus**](#getagentgridcsvexportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/export-csv/{task_id} | Poll async CSV export status|
|[**getImportStatus**](#getimportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/import-status/{import_id} | Get import status|
|[**importAgentGridCsv**](#importagentgridcsv) | **POST** /v2/agent_grids/{agent_grid_id}/import-csv | Import CSV|
|[**insertRow**](#insertrow) | **POST** /v2/agent_grids/{agent_grid_id}/rows | Insert a row|
|[**insertRowsBulk**](#insertrowsbulk) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk | Bulk insert rows|
|[**listAgentGrids**](#listagentgrids) | **GET** /v2/agent_grids/ | List all Flow Tables|
|[**searchAgentGrids**](#searchagentgrids) | **POST** /v2/agent_grids/search | Search Flow Tables|
|[**searchRows**](#searchrows) | **POST** /v2/agent_grids/{agent_grid_id}/search | Search rows|
|[**startAgentGridCsvExport**](#startagentgridcsvexport) | **POST** /v2/agent_grids/{agent_grid_id}/export-csv | Start async CSV export|
|[**updateAgentGrid**](#updateagentgrid) | **PUT** /v2/agent_grids/{agent_grid_id} | Update a Flow Table|
|[**updateAgentGridRow**](#updateagentgridrow) | **PUT** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Update a row|

# **bulkDeleteAgentGridRows**
> AgentGridBulkDeleteResponse bulkDeleteAgentGridRows(agentGridRowsBulkDeleteRequest)

Deletes multiple rows from the Flow Table. Accepts either an explicit ``row_ids`` list (max 1000) or a ``filters`` contract matching the search endpoint — exactly one of the two is required. A single call processes at most a fixed number of matched rows; if the filter matches more, the surplus rows remain in the table.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridRowsBulkDeleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridRowsBulkDeleteRequest: AgentGridRowsBulkDeleteRequest; //

const { status, data } = await apiInstance.bulkDeleteAgentGridRows(
    agentGridId,
    workspaceId,
    agentGridRowsBulkDeleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridRowsBulkDeleteRequest** | **AgentGridRowsBulkDeleteRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridBulkDeleteResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createAgentGrid**
> AgentGridResponse createAgentGrid(agentGridCreateRequest)

Creates a new Flow Table with the specified schema.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let workspaceId: string; // (default to undefined)
let agentGridCreateRequest: AgentGridCreateRequest; //

const { status, data } = await apiInstance.createAgentGrid(
    workspaceId,
    agentGridCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridCreateRequest** | **AgentGridCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteAgentGrid**
> Completed deleteAgentGrid()

Deletes a Flow Table and all its data.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAgentGrid(
    agentGridId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteAgentGridRow**
> Completed deleteAgentGridRow()

Deletes a single row from the Flow Table.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let rowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAgentGridRow(
    agentGridId,
    rowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridId** | [**string**] |  | defaults to undefined|
| **rowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAgentGrid**
> AgentGridResponse getAgentGrid()

Returns details of a specific Flow Table by ID.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAgentGrid(
    agentGridId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAgentGridCsvExportStatus**
> TaskResponse getAgentGridCsvExportStatus()

Poll the status of an async CSV export task. On SUCCESS the ``result`` field carries a public URL to the generated CSV.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let taskId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAgentGridCsvExportStatus(
    agentGridId,
    taskId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridId** | [**string**] |  | defaults to undefined|
| **taskId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getImportStatus**
> AgentGridImportStatusResponse getImportStatus()

Poll for the status of a CSV import. Returns progress, errors, and completion status.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let importId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getImportStatus(
    agentGridId,
    importId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridId** | [**string**] |  | defaults to undefined|
| **importId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridImportStatusResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **importAgentGridCsv**
> AgentGridImportStartResponse importAgentGridCsv()

Start importing rows from a CSV file. The import runs asynchronously. Use the returned import_id to poll for status.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let file: string; //CSV file to import (default to undefined)

const { status, data } = await apiInstance.importAgentGridCsv(
    agentGridId,
    workspaceId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **file** | [**string**] | CSV file to import | defaults to undefined|


### Return type

**AgentGridImportStartResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **insertRow**
> AgentGridRowInsertResponse insertRow(agentGridRowInsertRequest)

Inserts a single row into the Flow Table.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridRowInsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridRowInsertRequest: AgentGridRowInsertRequest; //

const { status, data } = await apiInstance.insertRow(
    agentGridId,
    workspaceId,
    agentGridRowInsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridRowInsertRequest** | **AgentGridRowInsertRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridRowInsertResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **insertRowsBulk**
> AgentGridBulkInsertResponse insertRowsBulk(agentGridRowsBulkInsertRequest)

Inserts multiple rows into the Flow Table.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridRowsBulkInsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridRowsBulkInsertRequest: AgentGridRowsBulkInsertRequest; //

const { status, data } = await apiInstance.insertRowsBulk(
    agentGridId,
    workspaceId,
    agentGridRowsBulkInsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridRowsBulkInsertRequest** | **AgentGridRowsBulkInsertRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridBulkInsertResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listAgentGrids**
> Array<AgentGridResponse> listAgentGrids()

Returns a list of all Flow Tables (Agent Grids) for the workspace.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAgentGrids(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AgentGridResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchAgentGrids**
> Array<AgentGridResponse> searchAgentGrids(agentGridSearchListRequest)

Returns Flow Tables (Agent Grids) for the workspace, optionally filtered by a case-insensitive substring match on name or description. An empty body returns the full list.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridSearchListRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let workspaceId: string; // (default to undefined)
let agentGridSearchListRequest: AgentGridSearchListRequest; //

const { status, data } = await apiInstance.searchAgentGrids(
    workspaceId,
    agentGridSearchListRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridSearchListRequest** | **AgentGridSearchListRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AgentGridResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchRows**
> AgentGridSearchResponse searchRows(agentGridSearchRequest)

Search rows in the Flow Table using full-text search.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridSearchRequest: AgentGridSearchRequest; //

const { status, data } = await apiInstance.searchRows(
    agentGridId,
    workspaceId,
    agentGridSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridSearchRequest** | **AgentGridSearchRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridSearchResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **startAgentGridCsvExport**
> TaskResponse startAgentGridCsvExport(agentGridExportCsvRequest)

Kick off an async CSV export of the Flow Table\'s rows honoring the active filter contract. Returns a task ID; poll ``GET /export-csv/{task_id}`` for the presigned download URL. Column order follows the grid\'s schema_definition so the export round-trips through Import CSV. Capped at 100,000 rows.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridExportCsvRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridExportCsvRequest: AgentGridExportCsvRequest; //

const { status, data } = await apiInstance.startAgentGridCsvExport(
    agentGridId,
    workspaceId,
    agentGridExportCsvRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridExportCsvRequest** | **AgentGridExportCsvRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAgentGrid**
> AgentGridResponse updateAgentGrid(agentGridUpdateRequest)

Updates a Flow Table\'s name and/or description. Both body fields are optional; only the provided fields are applied. The schema itself is immutable after creation.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridUpdateRequest: AgentGridUpdateRequest; //

const { status, data } = await apiInstance.updateAgentGrid(
    agentGridId,
    workspaceId,
    agentGridUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridUpdateRequest** | **AgentGridUpdateRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentGridResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAgentGridRow**
> { [key: string]: any; } updateAgentGridRow(agentGridRowUpdateRequest)

Partial-update a row\'s cells (inline edit). Only fields present in the ``data`` body are written; the rest of the row stays untouched. Unique-key fields cannot be edited in place — delete and re-insert the row instead.

### Example

```typescript
import {
    AgentGridsApi,
    Configuration,
    AgentGridRowUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentGridsApi(configuration);

let agentGridId: string; // (default to undefined)
let rowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentGridRowUpdateRequest: AgentGridRowUpdateRequest; //

const { status, data } = await apiInstance.updateAgentGridRow(
    agentGridId,
    rowId,
    workspaceId,
    agentGridRowUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentGridRowUpdateRequest** | **AgentGridRowUpdateRequest**|  | |
| **agentGridId** | [**string**] |  | defaults to undefined|
| **rowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**{ [key: string]: any; }**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

