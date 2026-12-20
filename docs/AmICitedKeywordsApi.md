# AmICitedKeywordsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**aiKeywordSearchVolume**](#aikeywordsearchvolume) | **POST** /v2/amicited/keywords/ai-search-volume | Ai Keyword Search Volume|
|[**getAiKeywordSearchVolume**](#getaikeywordsearchvolume) | **GET** /v2/amicited/keywords/ai-search-volume/{request_id} | Get Ai Keyword Search Volume|
|[**getUnifiedKeywords**](#getunifiedkeywords) | **GET** /v2/amicited/keywords/unified | Get Unified Keywords|
|[**rankedKeywordsForUrl**](#rankedkeywordsforurl) | **POST** /v2/amicited/keywords/ranked-for-url | Ranked Keywords For Url|

# **aiKeywordSearchVolume**
> AmICitedAiKeywordVolumesResponse aiKeywordSearchVolume(amICitedAiKeywordVolumeRequest)

Queue up to 1,000 AI keyword-demand phrases and return a request ID.  Globally deduplicated batches flush at 1,000 distinct phrases or after one hour. Cache hits are free; live work uses the workspace owner\'s current quota or credit pricing when vendor spend begins. Poll the returned ID.

### Example

```typescript
import {
    AmICitedKeywordsApi,
    Configuration,
    AmICitedAiKeywordVolumeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedAiKeywordVolumeRequest: AmICitedAiKeywordVolumeRequest; //

const { status, data } = await apiInstance.aiKeywordSearchVolume(
    workspaceId,
    amICitedAiKeywordVolumeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedAiKeywordVolumeRequest** | **AmICitedAiKeywordVolumeRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedAiKeywordVolumesResponse**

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

# **getAiKeywordSearchVolume**
> AmICitedAiKeywordVolumesResponse getAiKeywordSearchVolume()

Poll a queued AI keyword-volume request owned by this workspace.

### Example

```typescript
import {
    AmICitedKeywordsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordsApi(configuration);

let requestId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAiKeywordSearchVolume(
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

**AmICitedAiKeywordVolumesResponse**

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

# **getUnifiedKeywords**
> AmICitedUnifiedKeywordsResponse getUnifiedKeywords()

Return one page of the unified cross-channel keyword table.  One row per (keyword, country, device) carrying every connected platform\'s organic, paid and search-term metrics side by side, so a cross-channel report is a filter rather than a three-way join.

### Example

```typescript
import {
    AmICitedKeywordsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let brandSegment: BrandSegment; // (optional) (default to undefined)
let sortBy: DemandKeywordSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)
let organicWindow: Array<string>; // (optional) (default to undefined)
let organicComparisonWindow: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getUnifiedKeywords(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    brandSegment,
    sortBy,
    sortOrder,
    offset,
    limit,
    organicWindow,
    organicComparisonWindow
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **brandSegment** | **BrandSegment** |  | (optional) defaults to undefined|
| **sortBy** | **DemandKeywordSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **organicWindow** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **organicComparisonWindow** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedUnifiedKeywordsResponse**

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

# **rankedKeywordsForUrl**
> AmICitedRankedKeywordsResponse rankedKeywordsForUrl(amICitedRankedKeywordsRequest)

Return the top keywords a URL\'s domain ranks for in Google organic.  Cache-first (shared across tenants) and best-effort credit-charged on a live lookup. On any DataForSEO failure returns 502 so the client can fall back to adding the competitor / entering prompts manually.

### Example

```typescript
import {
    AmICitedKeywordsApi,
    Configuration,
    AmICitedRankedKeywordsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedRankedKeywordsRequest: AmICitedRankedKeywordsRequest; //

const { status, data } = await apiInstance.rankedKeywordsForUrl(
    workspaceId,
    amICitedRankedKeywordsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedRankedKeywordsRequest** | **AmICitedRankedKeywordsRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedRankedKeywordsResponse**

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

