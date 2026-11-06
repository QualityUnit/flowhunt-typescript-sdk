# AIStudioMCPApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAistudioMcpConnection**](#getaistudiomcpconnection) | **GET** /v2/aistudio/mcp | Get Aistudio Mcp Connection|
|[**listAistudioMcpConnections**](#listaistudiomcpconnections) | **GET** /v2/aistudio/mcp/connections | List Aistudio Mcp Connections|
|[**revokeAistudioMcpConnection**](#revokeaistudiomcpconnection) | **DELETE** /v2/aistudio/mcp/connections/{connection_id} | Revoke Aistudio Mcp Connection|

# **getAistudioMcpConnection**
> AIStudioMCPConnectionResponse getAistudioMcpConnection()

Return the always-on MCP endpoint URL and this workspace\'s eligibility.

### Example

```typescript
import {
    AIStudioMCPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIStudioMCPApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAistudioMcpConnection(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AIStudioMCPConnectionResponse**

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

# **listAistudioMcpConnections**
> AIStudioMCPConnectionsResponse listAistudioMcpConnections()

Return the clients holding a live OAuth grant on this workspace.

### Example

```typescript
import {
    AIStudioMCPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIStudioMCPApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAistudioMcpConnections(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AIStudioMCPConnectionsResponse**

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

# **revokeAistudioMcpConnection**
> Completed revokeAistudioMcpConnection()

Disconnect one client from this workspace\'s MCP endpoint.

### Example

```typescript
import {
    AIStudioMCPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIStudioMCPApi(configuration);

let connectionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.revokeAistudioMcpConnection(
    connectionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **connectionId** | [**string**] |  | defaults to undefined|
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

