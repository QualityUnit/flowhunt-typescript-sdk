# AmICitedIssuesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**listIssues**](#listissues) | **GET** /v2/amicited/issues | List Issues|
|[**setIssueStatus**](#setissuestatus) | **PATCH** /v2/amicited/issues/{issue_id} | Set Issue Status|
|[**startIssueScan**](#startissuescan) | **POST** /v2/amicited/issues/scan | Start Issue Scan|
|[**turnOnWeeklyAgent**](#turnonweeklyagent) | **POST** /v2/amicited/issues/weekly-agent | Turn On Weekly Agent|

# **listIssues**
> AmICitedIssuesResponse listIssues()

Return one AmICited domain\'s issues, sorted for display.

### Example

```typescript
import {
    AmICitedIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedIssuesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listIssues(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedIssuesResponse**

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

# **setIssueStatus**
> AmICitedIssueResponse setIssueStatus(amICitedIssueStatusRequest)

Mark one issue open, done or dismissed, and link the chat working on it.

### Example

```typescript
import {
    AmICitedIssuesApi,
    Configuration,
    AmICitedIssueStatusRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedIssuesApi(configuration);

let issueId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedIssueStatusRequest: AmICitedIssueStatusRequest; //

const { status, data } = await apiInstance.setIssueStatus(
    issueId,
    workspaceId,
    amICitedIssueStatusRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedIssueStatusRequest** | **AmICitedIssueStatusRequest**|  | |
| **issueId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIssueResponse**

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

# **startIssueScan**
> AmICitedIssueScanResponse startIssueScan(amICitedIssueScanRequest)

Start the first scan of a domain, or return the one already running.

### Example

```typescript
import {
    AmICitedIssuesApi,
    Configuration,
    AmICitedIssueScanRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedIssuesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedIssueScanRequest: AmICitedIssueScanRequest; //

const { status, data } = await apiInstance.startIssueScan(
    workspaceId,
    amICitedIssueScanRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedIssueScanRequest** | **AmICitedIssueScanRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIssueScanResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **turnOnWeeklyAgent**
> AmICitedWeeklyAgentResponse turnOnWeeklyAgent(amICitedIssueWeeklyAgentRequest)

Create the domain\'s weekly content-plan agent, or return the existing one.

### Example

```typescript
import {
    AmICitedIssuesApi,
    Configuration,
    AmICitedIssueWeeklyAgentRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedIssuesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedIssueWeeklyAgentRequest: AmICitedIssueWeeklyAgentRequest; //

const { status, data } = await apiInstance.turnOnWeeklyAgent(
    workspaceId,
    amICitedIssueWeeklyAgentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedIssueWeeklyAgentRequest** | **AmICitedIssueWeeklyAgentRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedWeeklyAgentResponse**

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

