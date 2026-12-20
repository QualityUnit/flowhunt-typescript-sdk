# AmICitedCrUXApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getDashboardSummary**](#getdashboardsummary) | **GET** /v2/amicited/crux/dashboard-summary | Get Dashboard Summary|
|[**getDomainHistory**](#getdomainhistory) | **GET** /v2/amicited/crux/domains/{domain_id}/history | Get Domain History|
|[**getDomainImportStatus**](#getdomainimportstatus) | **GET** /v2/amicited/crux/domains/{domain_id}/import-status | Get Domain Import Status|
|[**getDomainPerformanceImpact**](#getdomainperformanceimpact) | **GET** /v2/amicited/crux/domains/{domain_id}/performance-impact | Get Domain Performance Impact|
|[**getPromptPerformanceImpact**](#getpromptperformanceimpact) | **GET** /v2/amicited/crux/prompts/{prompt_id}/performance-impact | Get Prompt Performance Impact|
|[**getUrlWebVitals**](#geturlwebvitals) | **GET** /v2/amicited/crux/domains/{domain_id}/url-web-vitals | Get Url Web Vitals|
|[**triggerDomainImport**](#triggerdomainimport) | **POST** /v2/amicited/crux/domains/{domain_id}/import | Trigger Domain Import|

# **getDashboardSummary**
> CruxDashboardSummaryResponse getDashboardSummary()

CrUX homepage summary for the domain dashboard.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to summarise (default to undefined)

const { status, data } = await apiInstance.getDashboardSummary(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to summarise | defaults to undefined|


### Return type

**CruxDashboardSummaryResponse**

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

# **getDomainHistory**
> CruxHistoryResponse getDomainHistory()

Live CrUX History API timeline; NEVER persisted.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getDomainHistory(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CruxHistoryResponse**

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

# **getDomainImportStatus**
> CruxImportStatusResponse getDomainImportStatus()

Whether the domain\'s CrUX web-vitals import has run, and when last.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getDomainImportStatus(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CruxImportStatusResponse**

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

# **getDomainPerformanceImpact**
> CruxPerformanceImpactResponse getDomainPerformanceImpact()

Domain-wide performance-impact rows across all of the domain\'s prompts.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getDomainPerformanceImpact(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CruxPerformanceImpactResponse**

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

# **getPromptPerformanceImpact**
> CruxPerformanceImpactResponse getPromptPerformanceImpact()

Heatmap rows for a prompt\'s cited URLs with stored CrUX data, over the prompt detail\'s window when one is given.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let promptId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain the prompt belongs to (default to undefined)
let days: number; //Window size ending today (UTC); omitted, the latest citations. (optional) (default to undefined)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)

const { status, data } = await apiInstance.getPromptPerformanceImpact(
    promptId,
    workspaceId,
    domainId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the prompt belongs to | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC); omitted, the latest citations. | (optional) defaults to undefined|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|


### Return type

**CruxPerformanceImpactResponse**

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

# **getUrlWebVitals**
> CruxUrlWebVitalsResponse getUrlWebVitals()

Stored Core Web Vitals for one URL, falling back to its origin.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let domainId: string; // (default to undefined)
let url: string; //URL to read field data for (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getUrlWebVitals(
    domainId,
    url,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **url** | [**string**] | URL to read field data for | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CruxUrlWebVitalsResponse**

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

# **triggerDomainImport**
> CruxImportTriggerResponse triggerDomainImport()

Manually (re-)schedule the CrUX web-vitals import for this domain.

### Example

```typescript
import {
    AmICitedCrUXApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCrUXApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.triggerDomainImport(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CruxImportTriggerResponse**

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

