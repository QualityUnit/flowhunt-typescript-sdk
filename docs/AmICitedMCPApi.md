# AmICitedMCPApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAmicitedMcpConnection**](#getamicitedmcpconnection) | **GET** /v2/amicited/mcp | Get Amicited Mcp Connection|
|[**listAmicitedMcpConnections**](#listamicitedmcpconnections) | **GET** /v2/amicited/mcp/connections | List Amicited Mcp Connections|
|[**revokeAmicitedMcpConnection**](#revokeamicitedmcpconnection) | **DELETE** /v2/amicited/mcp/connections/{connection_id} | Revoke Amicited Mcp Connection|

# **getAmicitedMcpConnection**
> AmICitedMCPConnectionResponse getAmicitedMcpConnection()

Return the always-on MCP endpoint URL and this workspace\'s eligibility.

### Example

```typescript
import {
    AmICitedMCPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMCPApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAmicitedMcpConnection(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedMCPConnectionResponse**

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

# **listAmicitedMcpConnections**
> AmICitedMCPConnectionsResponse listAmicitedMcpConnections()

Return the clients holding a live OAuth grant on this workspace.

### Example

```typescript
import {
    AmICitedMCPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMCPApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedMcpConnections(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedMCPConnectionsResponse**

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

# **revokeAmicitedMcpConnection**
> Completed revokeAmicitedMcpConnection()

Disconnect one client from this workspace\'s MCP endpoint.

### Example

```typescript
import {
    AmICitedMCPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMCPApi(configuration);

let connectionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.revokeAmicitedMcpConnection(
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

