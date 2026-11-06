# AmICitedMarketingMixApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**cancelJob**](#canceljob) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id}/cancel | Cancel Job|
|[**createModel**](#createmodel) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models | Create Model|
|[**deleteModel**](#deletemodel) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Delete Model|
|[**deleteVersion**](#deleteversion) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Delete Version|
|[**getCampaignGroupSuggestion**](#getcampaigngroupsuggestion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions/{task_id} | Get Campaign Group Suggestion|
|[**getJob**](#getjob) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id} | Get Job|
|[**getModel**](#getmodel) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Get Model|
|[**getStatus**](#getstatus) | **GET** /v2/amicited/marketing-mix | Get Status|
|[**getVersion**](#getversion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Get Version|
|[**listCampaigns**](#listcampaigns) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaigns | List Campaigns|
|[**listGa4Events**](#listga4events) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/ga4-events | List Ga4 Events|
|[**listJobs**](#listjobs) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs | List Jobs|
|[**listModels**](#listmodels) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models | List Models|
|[**listScenarios**](#listscenarios) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | List Scenarios|
|[**listVersions**](#listversions) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions | List Versions|
|[**readiness**](#readiness) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/readiness | Readiness|
|[**scenario**](#scenario) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | Scenario|
|[**sourceMetadata**](#sourcemetadata) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/source-metadata | Source Metadata|
|[**startCampaignGroupSuggestion**](#startcampaigngroupsuggestion) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions | Start Campaign Group Suggestion|
|[**train**](#train) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/train | Train|
|[**updateModel**](#updatemodel) | **PATCH** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Update Model|

# **cancelJob**
> MmmJobResponse cancelJob()

Cancel job.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let jobId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelJob(
    domainId,
    modelId,
    jobId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **jobId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmJobResponse**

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

# **createModel**
> MmmModelSummaryResponse createModel(mmmModelCreateRequest)

Create model.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration,
    MmmModelCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let mmmModelCreateRequest: MmmModelCreateRequest; //

const { status, data } = await apiInstance.createModel(
    domainId,
    workspaceId,
    mmmModelCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mmmModelCreateRequest** | **MmmModelCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmModelSummaryResponse**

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

# **deleteModel**
> Completed deleteModel()

Delete model.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteModel(
    domainId,
    modelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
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

# **deleteVersion**
> Completed deleteVersion()

Delete version.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let versionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteVersion(
    domainId,
    modelId,
    versionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **versionId** | [**string**] |  | defaults to undefined|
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

# **getCampaignGroupSuggestion**
> MmmCampaignGroupSuggestionResponse getCampaignGroupSuggestion()

Return a campaign-group suggestion\'s state and, once done, its groups.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let taskId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getCampaignGroupSuggestion(
    domainId,
    taskId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **taskId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmCampaignGroupSuggestionResponse**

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

# **getJob**
> MmmJobResponse getJob()

Return job.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let jobId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getJob(
    domainId,
    modelId,
    jobId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **jobId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmJobResponse**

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

# **getModel**
> MmmModelResponse getModel()

Return model.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getModel(
    domainId,
    modelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmModelResponse**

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

# **getStatus**
> MmmWorkspaceStatusResponse getStatus()

Return status.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getStatus(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmWorkspaceStatusResponse**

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

# **getVersion**
> MmmModelVersionResponse getVersion()

Return version.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let versionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getVersion(
    domainId,
    modelId,
    versionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **versionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmModelVersionResponse**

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

# **listCampaigns**
> MmmCampaignListResponse listCampaigns()

Return the domain\'s ad campaigns in a window, to split a platform by.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let start: string; // (default to undefined)
let end: string; // (default to undefined)
let platform: Array<string>; // (default to undefined)

const { status, data } = await apiInstance.listCampaigns(
    domainId,
    workspaceId,
    start,
    end,
    platform
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **start** | [**string**] |  | defaults to undefined|
| **end** | [**string**] |  | defaults to undefined|
| **platform** | **Array&lt;string&gt;** |  | defaults to undefined|


### Return type

**MmmCampaignListResponse**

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

# **listGa4Events**
> MmmGa4EventListResponse listGa4Events()

Return the GA4 event names a domain recorded, to pick an event goal.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let start: string; // (default to undefined)
let end: string; // (default to undefined)

const { status, data } = await apiInstance.listGa4Events(
    domainId,
    workspaceId,
    start,
    end
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **start** | [**string**] |  | defaults to undefined|
| **end** | [**string**] |  | defaults to undefined|


### Return type

**MmmGa4EventListResponse**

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

# **listJobs**
> MmmJobListResponse listJobs()

Return jobs.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listJobs(
    domainId,
    modelId,
    workspaceId,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**MmmJobListResponse**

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

# **listModels**
> MmmModelListResponse listModels()

Return models.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listModels(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmModelListResponse**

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

# **listScenarios**
> MmmScenarioListResponse listScenarios()

Return scenarios.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listScenarios(
    domainId,
    modelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmScenarioListResponse**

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

# **listVersions**
> MmmModelVersionListResponse listVersions()

Return versions.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listVersions(
    domainId,
    modelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmModelVersionListResponse**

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

# **readiness**
> MmmReadinessResponse readiness()

Check this operation.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.readiness(
    domainId,
    modelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmReadinessResponse**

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

# **scenario**
> MmmJobResponse scenario(mmmScenarioStartRequest)

Handle scenario.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration,
    MmmScenarioStartRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let mmmScenarioStartRequest: MmmScenarioStartRequest; //

const { status, data } = await apiInstance.scenario(
    domainId,
    modelId,
    workspaceId,
    mmmScenarioStartRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mmmScenarioStartRequest** | **MmmScenarioStartRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmJobResponse**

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

# **sourceMetadata**
> MmmSourceMetadataResponse sourceMetadata()

Return metadata.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.sourceMetadata(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmSourceMetadataResponse**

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

# **startCampaignGroupSuggestion**
> MmmCampaignGroupSuggestionResponse startCampaignGroupSuggestion(mmmCampaignGroupSuggestionRequest)

Start an AI suggestion of campaign groups; poll it by its id.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration,
    MmmCampaignGroupSuggestionRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let mmmCampaignGroupSuggestionRequest: MmmCampaignGroupSuggestionRequest; //

const { status, data } = await apiInstance.startCampaignGroupSuggestion(
    domainId,
    workspaceId,
    mmmCampaignGroupSuggestionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mmmCampaignGroupSuggestionRequest** | **MmmCampaignGroupSuggestionRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmCampaignGroupSuggestionResponse**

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

# **train**
> MmmJobResponse train(mmmJobStartRequest)

Handle train.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration,
    MmmJobStartRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let mmmJobStartRequest: MmmJobStartRequest; //

const { status, data } = await apiInstance.train(
    domainId,
    modelId,
    workspaceId,
    mmmJobStartRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mmmJobStartRequest** | **MmmJobStartRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmJobResponse**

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

# **updateModel**
> MmmModelSummaryResponse updateModel(mmmModelUpdateRequest)

Update model.

### Example

```typescript
import {
    AmICitedMarketingMixApi,
    Configuration,
    MmmModelUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedMarketingMixApi(configuration);

let domainId: string; // (default to undefined)
let modelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let mmmModelUpdateRequest: MmmModelUpdateRequest; //

const { status, data } = await apiInstance.updateModel(
    domainId,
    modelId,
    workspaceId,
    mmmModelUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mmmModelUpdateRequest** | **MmmModelUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **modelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MmmModelSummaryResponse**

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

