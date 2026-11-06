# MCPConnectorsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createMcpConnector**](#createmcpconnector) | **POST** /v2/mcp_connectors/create | Create Mcp Connector|
|[**deleteMcpConnector**](#deletemcpconnector) | **DELETE** /v2/mcp_connectors/{connector_id} | Delete Mcp Connector|
|[**getMcpConnector**](#getmcpconnector) | **GET** /v2/mcp_connectors/{connector_id} | Get Mcp Connector|
|[**mcpConnectorOauthAuthorizationUrl**](#mcpconnectoroauthauthorizationurl) | **GET** /v2/mcp_connectors/oauth/requests/{request_id}/url | Mcp Connector Oauth Authorization Url|
|[**searchMcpConnectors**](#searchmcpconnectors) | **POST** /v2/mcp_connectors/search | Search Mcp Connectors|
|[**startMcpConnectorOauth**](#startmcpconnectoroauth) | **POST** /v2/mcp_connectors/{connector_id}/oauth/authorize | Start Mcp Connector Oauth|
|[**testMcpConnector**](#testmcpconnector) | **POST** /v2/mcp_connectors/{connector_id}/test | Test Mcp Connector|
|[**updateMcpConnector**](#updatemcpconnector) | **PUT** /v2/mcp_connectors/{connector_id} | Update Mcp Connector|

# **createMcpConnector**
> MCPConnectorResponse createMcpConnector(mCPConnectorCreateRequest)


### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration,
    MCPConnectorCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let workspaceId: string; // (default to undefined)
let mCPConnectorCreateRequest: MCPConnectorCreateRequest; //

const { status, data } = await apiInstance.createMcpConnector(
    workspaceId,
    mCPConnectorCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mCPConnectorCreateRequest** | **MCPConnectorCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MCPConnectorResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteMcpConnector**
> Completed deleteMcpConnector()


### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let connectorId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteMcpConnector(
    connectorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **connectorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMcpConnector**
> MCPConnectorResponse getMcpConnector()


### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let connectorId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getMcpConnector(
    connectorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **connectorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MCPConnectorResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mcpConnectorOauthAuthorizationUrl**
> MCPConnectorOAuthAuthorizationUrlResponse mcpConnectorOauthAuthorizationUrl()

Return the provider redirect for the calling user\'s own live request.  The ``mcp_auth_required`` flow event deliberately no longer carries it, so the authentication card asks here — authenticated, and refused to anyone but the user the request was minted for.

### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let requestId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.mcpConnectorOauthAuthorizationUrl(
    requestId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **requestId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MCPConnectorOAuthAuthorizationUrlResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchMcpConnectors**
> Array<MCPConnectorResponse> searchMcpConnectors(mCPConnectorSearchRequest)


### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration,
    MCPConnectorSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let workspaceId: string; // (default to undefined)
let mCPConnectorSearchRequest: MCPConnectorSearchRequest; //

const { status, data } = await apiInstance.searchMcpConnectors(
    workspaceId,
    mCPConnectorSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mCPConnectorSearchRequest** | **MCPConnectorSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<MCPConnectorResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **startMcpConnectorOauth**
> MCPConnectorOAuthStartResponse startMcpConnectorOauth()

Start a per-user OAuth authorization for this connector.

### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let connectorId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let returnRoute: string; // (default to undefined)

const { status, data } = await apiInstance.startMcpConnectorOauth(
    connectorId,
    workspaceId,
    returnRoute
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **connectorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **returnRoute** | [**string**] |  | defaults to undefined|


### Return type

**MCPConnectorOAuthStartResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **testMcpConnector**
> MCPConnectorTestResponse testMcpConnector()


### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let connectorId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.testMcpConnector(
    connectorId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **connectorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MCPConnectorTestResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateMcpConnector**
> MCPConnectorResponse updateMcpConnector(mCPConnectorUpdateRequest)


### Example

```typescript
import {
    MCPConnectorsApi,
    Configuration,
    MCPConnectorUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MCPConnectorsApi(configuration);

let connectorId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let mCPConnectorUpdateRequest: MCPConnectorUpdateRequest; //

const { status, data } = await apiInstance.updateMcpConnector(
    connectorId,
    workspaceId,
    mCPConnectorUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mCPConnectorUpdateRequest** | **MCPConnectorUpdateRequest**|  | |
| **connectorId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MCPConnectorResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

