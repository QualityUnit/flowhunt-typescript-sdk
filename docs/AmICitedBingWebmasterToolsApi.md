# AmICitedBingWebmasterToolsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**generateIndexnowKey**](#generateindexnowkey) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/generate-key | Generate Indexnow Key|
|[**getBingWmtCrawlIssues**](#getbingwmtcrawlissues) | **GET** /v2/amicited/bing-webmaster-platform/crawl/issues | Get Bing Wmt Crawl Issues|
|[**getBingWmtCrawlStats**](#getbingwmtcrawlstats) | **GET** /v2/amicited/bing-webmaster-platform/crawl/stats | Get Bing Wmt Crawl Stats|
|[**getBingWmtDirectories**](#getbingwmtdirectories) | **GET** /v2/amicited/bing-webmaster-platform/directories | Get Bing Wmt Directories|
|[**getBingWmtOverview**](#getbingwmtoverview) | **GET** /v2/amicited/bing-webmaster-platform/overview | Get Bing Wmt Overview|
|[**getBingWmtPages**](#getbingwmtpages) | **GET** /v2/amicited/bing-webmaster-platform/pages | Get Bing Wmt Pages|
|[**getBingWmtQueries**](#getbingwmtqueries) | **GET** /v2/amicited/bing-webmaster-platform/queries | Get Bing Wmt Queries|
|[**getBingWmtUrlSubmissionQuota**](#getbingwmturlsubmissionquota) | **GET** /v2/amicited/bing-webmaster-platform/url-submission/quota | Get Bing Wmt Url Submission Quota|
|[**getIndexnowStatus**](#getindexnowstatus) | **GET** /v2/amicited/bing-webmaster-platform/indexnow/ | Get Indexnow Status|
|[**setIndexnowAutoSubmit**](#setindexnowautosubmit) | **PATCH** /v2/amicited/bing-webmaster-platform/indexnow/auto-submit | Set Indexnow Auto Submit|
|[**setIndexnowKey**](#setindexnowkey) | **PUT** /v2/amicited/bing-webmaster-platform/indexnow/key | Set Indexnow Key|
|[**submitBingWmtUrl**](#submitbingwmturl) | **POST** /v2/amicited/bing-webmaster-platform/url-submission | Submit Bing Wmt Url|
|[**submitBingWmtUrlBatch**](#submitbingwmturlbatch) | **POST** /v2/amicited/bing-webmaster-platform/url-submission/batch | Submit Bing Wmt Url Batch|
|[**submitIndexnowUrls**](#submitindexnowurls) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/submit | Submit Indexnow Urls|
|[**verifyIndexnowKeyFile**](#verifyindexnowkeyfile) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/verify-key-file | Verify Indexnow Key File|

# **generateIndexnowKey**
> IndexNowStatusResponse generateIndexnowKey(indexNowScopedRequest)

Generate and store a random encrypted key.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    IndexNowScopedRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let indexNowScopedRequest: IndexNowScopedRequest; //

const { status, data } = await apiInstance.generateIndexnowKey(
    indexNowScopedRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **indexNowScopedRequest** | **IndexNowScopedRequest**|  | |


### Return type

**IndexNowStatusResponse**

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

# **getBingWmtCrawlIssues**
> BingWMTCrawlIssuesResponse getBingWmtCrawlIssues()

Return live crawl issues for the mapped Bing site.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getBingWmtCrawlIssues(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**BingWMTCrawlIssuesResponse**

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

# **getBingWmtCrawlStats**
> BingWMTCrawlStatsResponse getBingWmtCrawlStats()

Return live crawl statistics for the mapped Bing site.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getBingWmtCrawlStats(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**BingWMTCrawlStatsResponse**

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

# **getBingWmtDirectories**
> BingWMTGroupedResponse getBingWmtDirectories()

Return the immediate child directories of `directory`, with their totals.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getBingWmtDirectories(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    group,
    search,
    page,
    query,
    directory,
    minImpressions,
    positionMin,
    positionMax,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**BingWMTGroupedResponse**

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

# **getBingWmtOverview**
> BingWMTOverviewResponse getBingWmtOverview()

Return Bing totals and trends for current and comparison periods.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getBingWmtOverview(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    group,
    search,
    page,
    query,
    directory,
    minImpressions,
    positionMin,
    positionMax,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**BingWMTOverviewResponse**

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

# **getBingWmtPages**
> BingWMTGroupedResponse getBingWmtPages()

Return a filtered page-grain Bing report page.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getBingWmtPages(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    group,
    search,
    page,
    query,
    directory,
    minImpressions,
    positionMin,
    positionMax,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**BingWMTGroupedResponse**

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

# **getBingWmtQueries**
> BingWMTGroupedResponse getBingWmtQueries()

Return a filtered query-grain Bing report page.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getBingWmtQueries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    group,
    search,
    page,
    query,
    directory,
    minImpressions,
    positionMin,
    positionMax,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**BingWMTGroupedResponse**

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

# **getBingWmtUrlSubmissionQuota**
> BingWMTURLSubmissionQuotaResponse getBingWmtUrlSubmissionQuota()

Return live URL submission quota for the mapped Bing site.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getBingWmtUrlSubmissionQuota(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**BingWMTURLSubmissionQuotaResponse**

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

# **getIndexnowStatus**
> IndexNowStatusResponse getIndexnowStatus()

Return stored-key and verification-file setup state.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getIndexnowStatus(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**IndexNowStatusResponse**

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

# **setIndexnowAutoSubmit**
> IndexNowStatusResponse setIndexnowAutoSubmit(indexNowSetAutoSubmitRequest)

Toggle added-URL automatic submission.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    IndexNowSetAutoSubmitRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let indexNowSetAutoSubmitRequest: IndexNowSetAutoSubmitRequest; //

const { status, data } = await apiInstance.setIndexnowAutoSubmit(
    indexNowSetAutoSubmitRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **indexNowSetAutoSubmitRequest** | **IndexNowSetAutoSubmitRequest**|  | |


### Return type

**IndexNowStatusResponse**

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

# **setIndexnowKey**
> IndexNowStatusResponse setIndexnowKey(indexNowSetKeyRequest)

Validate and store a caller-provided key.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    IndexNowSetKeyRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let indexNowSetKeyRequest: IndexNowSetKeyRequest; //

const { status, data } = await apiInstance.setIndexnowKey(
    indexNowSetKeyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **indexNowSetKeyRequest** | **IndexNowSetKeyRequest**|  | |


### Return type

**IndexNowStatusResponse**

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

# **submitBingWmtUrl**
> BingWMTURLSubmissionResponse submitBingWmtUrl(bingWMTURLSubmissionRequest)

Submit one URL to the mapped Bing site.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    BingWMTURLSubmissionRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let bingWMTURLSubmissionRequest: BingWMTURLSubmissionRequest; //

const { status, data } = await apiInstance.submitBingWmtUrl(
    bingWMTURLSubmissionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **bingWMTURLSubmissionRequest** | **BingWMTURLSubmissionRequest**|  | |


### Return type

**BingWMTURLSubmissionResponse**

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

# **submitBingWmtUrlBatch**
> BingWMTURLSubmissionResponse submitBingWmtUrlBatch(bingWMTBatchURLSubmissionRequest)

Submit one URL batch to the mapped Bing site.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    BingWMTBatchURLSubmissionRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let bingWMTBatchURLSubmissionRequest: BingWMTBatchURLSubmissionRequest; //

const { status, data } = await apiInstance.submitBingWmtUrlBatch(
    bingWMTBatchURLSubmissionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **bingWMTBatchURLSubmissionRequest** | **BingWMTBatchURLSubmissionRequest**|  | |


### Return type

**BingWMTURLSubmissionResponse**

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

# **submitIndexnowUrls**
> IndexNowSubmitResponse submitIndexnowUrls(indexNowSubmitRequest)

Submit one bounded domain-owned URL batch.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    IndexNowSubmitRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let indexNowSubmitRequest: IndexNowSubmitRequest; //

const { status, data } = await apiInstance.submitIndexnowUrls(
    indexNowSubmitRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **indexNowSubmitRequest** | **IndexNowSubmitRequest**|  | |


### Return type

**IndexNowSubmitResponse**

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

# **verifyIndexnowKeyFile**
> IndexNowKeyFileResponse verifyIndexnowKeyFile(indexNowScopedRequest)

Re-read the domain\'s key file and report whether it proves ownership.

### Example

```typescript
import {
    AmICitedBingWebmasterToolsApi,
    Configuration,
    IndexNowScopedRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBingWebmasterToolsApi(configuration);

let indexNowScopedRequest: IndexNowScopedRequest; //

const { status, data } = await apiInstance.verifyIndexnowKeyFile(
    indexNowScopedRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **indexNowScopedRequest** | **IndexNowScopedRequest**|  | |


### Return type

**IndexNowKeyFileResponse**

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

