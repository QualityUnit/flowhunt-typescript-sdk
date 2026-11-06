# AmICitedFreeToolsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAmicitedBrandVisibilityRun**](#getamicitedbrandvisibilityrun) | **GET** /v2/amicited/free-tools/brand-visibility/runs/{run_id} | Get Amicited Brand Visibility Run|
|[**getAmicitedLlmsTxtRun**](#getamicitedllmstxtrun) | **GET** /v2/amicited/free-tools/llms-txt/runs/{run_id} | Get Amicited Llms Txt Run|
|[**getAmicitedQueryFanoutRun**](#getamicitedqueryfanoutrun) | **GET** /v2/amicited/free-tools/query-fanout/runs/{run_id} | Get Amicited Query Fanout Run|
|[**getAmicitedSiteHealthRun**](#getamicitedsitehealthrun) | **GET** /v2/amicited/free-tools/site-health/runs/{run_id} | Get Amicited Site Health Run|
|[**getAmicitedWatermarkDetectionRun**](#getamicitedwatermarkdetectionrun) | **GET** /v2/amicited/free-tools/watermark-detection/runs/{run_id} | Get Amicited Watermark Detection Run|
|[**getAmicitedWatermarkRemovalRun**](#getamicitedwatermarkremovalrun) | **GET** /v2/amicited/free-tools/watermark-removal/runs/{run_id} | Get Amicited Watermark Removal Run|
|[**startAmicitedBrandVisibilityRun**](#startamicitedbrandvisibilityrun) | **POST** /v2/amicited/free-tools/brand-visibility/runs | Start Amicited Brand Visibility Run|
|[**startAmicitedLlmsTxtRun**](#startamicitedllmstxtrun) | **POST** /v2/amicited/free-tools/llms-txt/runs | Start Amicited Llms Txt Run|
|[**startAmicitedQueryFanoutRun**](#startamicitedqueryfanoutrun) | **POST** /v2/amicited/free-tools/query-fanout/runs | Start Amicited Query Fanout Run|
|[**startAmicitedSiteHealthRun**](#startamicitedsitehealthrun) | **POST** /v2/amicited/free-tools/site-health/runs | Start Amicited Site Health Run|
|[**startAmicitedWatermarkDetectionRun**](#startamicitedwatermarkdetectionrun) | **POST** /v2/amicited/free-tools/watermark-detection/runs | Start Amicited Watermark Detection Run|
|[**startAmicitedWatermarkRemovalRun**](#startamicitedwatermarkremovalrun) | **POST** /v2/amicited/free-tools/watermark-removal/runs | Start Amicited Watermark Removal Run|

# **getAmicitedBrandVisibilityRun**
> AmICitedBrandVisibilityRunResponse getAmicitedBrandVisibilityRun()

Poll a Brand Visibility report.  Returns the same document throughout: ``status`` plus a per-provider ``status`` the client renders as the loading indicator, filling in scores as each model finishes. 404 once the run\'s Redis TTL has lapsed.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAmicitedBrandVisibilityRun(
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedBrandVisibilityRunResponse**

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

# **getAmicitedLlmsTxtRun**
> AmICitedLlmsTxtRunResponse getAmicitedLlmsTxtRun()

Poll an llms.txt run; 404 once its Redis TTL has lapsed.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAmicitedLlmsTxtRun(
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedLlmsTxtRunResponse**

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

# **getAmicitedQueryFanoutRun**
> AmICitedQueryFanOutRunResponse getAmicitedQueryFanoutRun()

Poll a Query Fan-Out run; 404 once its Redis TTL has lapsed.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAmicitedQueryFanoutRun(
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedQueryFanOutRunResponse**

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

# **getAmicitedSiteHealthRun**
> AmICitedSiteHealthRunResponse getAmicitedSiteHealthRun()

Poll a Website Health Check; 404 once its Redis TTL has lapsed.  Returns the same document throughout: ``phase`` climbs through the probe\'s stages while ``report`` fills in a pillar at a time, so the client can render a progressing score before the run finishes.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAmicitedSiteHealthRun(
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedSiteHealthRunResponse**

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

# **getAmicitedWatermarkDetectionRun**
> AmICitedWatermarkDetectionRunResponse getAmicitedWatermarkDetectionRun()

Poll detector-scoped text watermark verification.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAmicitedWatermarkDetectionRun(
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedWatermarkDetectionRunResponse**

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

# **getAmicitedWatermarkRemovalRun**
> AmICitedWatermarkRemovalRunResponse getAmicitedWatermarkRemovalRun()

Poll a server-configured semantic transformation.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAmicitedWatermarkRemovalRun(
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedWatermarkRemovalRunResponse**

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

# **startAmicitedBrandVisibilityRun**
> AmICitedBrandVisibilityRunResponse startAmicitedBrandVisibilityRun(amICitedBrandVisibilityRunRequest)

Start a free AI Brand Visibility report and return it in ``pending``.  The report asks ChatGPT, Gemini and Perplexity the same question about the website and scores each answer. Poll ``GET /brand-visibility/runs/{run_id}`` for progress and the result; the run is kept in Redis for an hour and is not stored beyond that.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration,
    AmICitedBrandVisibilityRunRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedBrandVisibilityRunRequest: AmICitedBrandVisibilityRunRequest; //

const { status, data } = await apiInstance.startAmicitedBrandVisibilityRun(
    workspaceId,
    amICitedBrandVisibilityRunRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedBrandVisibilityRunRequest** | **AmICitedBrandVisibilityRunRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedBrandVisibilityRunResponse**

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

# **startAmicitedLlmsTxtRun**
> AmICitedLlmsTxtRunResponse startAmicitedLlmsTxtRun(amICitedLlmsTxtRunRequest)

Start a free llms.txt generation and return it in ``pending``.  Reads the site\'s robots.txt/sitemap and writes the curated ``llms.txt`` an AI assistant is meant to read instead of crawling everything. Poll ``GET /llms-txt/runs/{run_id}``; the run is kept in Redis for an hour and is not stored beyond that.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration,
    AmICitedLlmsTxtRunRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedLlmsTxtRunRequest: AmICitedLlmsTxtRunRequest; //

const { status, data } = await apiInstance.startAmicitedLlmsTxtRun(
    workspaceId,
    amICitedLlmsTxtRunRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedLlmsTxtRunRequest** | **AmICitedLlmsTxtRunRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedLlmsTxtRunResponse**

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

# **startAmicitedQueryFanoutRun**
> AmICitedQueryFanOutRunResponse startAmicitedQueryFanoutRun(amICitedQueryFanOutRunRequest)

Start a free ChatGPT Query Fan-Out and return it in ``pending``.  Expands one seed query into the sub-queries an AI assistant would run behind it, each tagged with a category. Poll ``GET /query-fanout/runs/{run_id}``; the run is kept in Redis for an hour and is not stored beyond that.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration,
    AmICitedQueryFanOutRunRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedQueryFanOutRunRequest: AmICitedQueryFanOutRunRequest; //

const { status, data } = await apiInstance.startAmicitedQueryFanoutRun(
    workspaceId,
    amICitedQueryFanOutRunRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedQueryFanOutRunRequest** | **AmICitedQueryFanOutRunRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedQueryFanOutRunResponse**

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

# **startAmicitedSiteHealthRun**
> AmICitedSiteHealthRunResponse startAmicitedSiteHealthRun(amICitedSiteHealthRunRequest)

Start a free Website Health Check and return it in ``pending``.  Measures speed, crawlability, AI readability and reliability from a small page sample, robots.txt, sitemap.xml, llms.txt and Chrome UX Report field data, then scores the site and ranks the fixes worth doing first. Poll ``GET /site-health/runs/{run_id}``; the run is kept in Redis for an hour and is not stored beyond that.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration,
    AmICitedSiteHealthRunRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedSiteHealthRunRequest: AmICitedSiteHealthRunRequest; //

const { status, data } = await apiInstance.startAmicitedSiteHealthRun(
    workspaceId,
    amICitedSiteHealthRunRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedSiteHealthRunRequest** | **AmICitedSiteHealthRunRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedSiteHealthRunResponse**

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

# **startAmicitedWatermarkDetectionRun**
> AmICitedWatermarkDetectionRunResponse startAmicitedWatermarkDetectionRun(amICitedWatermarkRunRequest)

Start detector-scoped text watermark verification.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration,
    AmICitedWatermarkRunRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedWatermarkRunRequest: AmICitedWatermarkRunRequest; //

const { status, data } = await apiInstance.startAmicitedWatermarkDetectionRun(
    workspaceId,
    amICitedWatermarkRunRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedWatermarkRunRequest** | **AmICitedWatermarkRunRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedWatermarkDetectionRunResponse**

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

# **startAmicitedWatermarkRemovalRun**
> AmICitedWatermarkRemovalRunResponse startAmicitedWatermarkRemovalRun(amICitedWatermarkRunRequest)

Start a server-configured, reviewable semantic transformation.

### Example

```typescript
import {
    AmICitedFreeToolsApi,
    Configuration,
    AmICitedWatermarkRunRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedFreeToolsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedWatermarkRunRequest: AmICitedWatermarkRunRequest; //

const { status, data } = await apiInstance.startAmicitedWatermarkRemovalRun(
    workspaceId,
    amICitedWatermarkRunRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedWatermarkRunRequest** | **AmICitedWatermarkRunRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedWatermarkRemovalRunResponse**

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

