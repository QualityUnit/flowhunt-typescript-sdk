# AmICitedGoogleSearchConsoleApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteGscSitemap**](#deletegscsitemap) | **DELETE** /v2/amicited/google-search-platform/sitemaps | Delete Gsc Sitemap|
|[**getGscAdvancedReport**](#getgscadvancedreport) | **GET** /v2/amicited/google-search-platform/advanced | Get Gsc Advanced Report|
|[**getGscCountries**](#getgsccountries) | **GET** /v2/amicited/google-search-platform/countries | Get Gsc Countries|
|[**getGscCountryInsights**](#getgsccountryinsights) | **GET** /v2/amicited/google-search-platform/countries/insights | Get Gsc Country Insights|
|[**getGscDevices**](#getgscdevices) | **GET** /v2/amicited/google-search-platform/devices | Get Gsc Devices|
|[**getGscDirectories**](#getgscdirectories) | **GET** /v2/amicited/google-search-platform/directories | Get Gsc Directories|
|[**getGscHourlyInsight**](#getgschourlyinsight) | **GET** /v2/amicited/google-search-platform/hourly-insights | Get Gsc Hourly Insight|
|[**getGscIndexCoverage**](#getgscindexcoverage) | **GET** /v2/amicited/google-search-platform/index-coverage | Get Gsc Index Coverage|
|[**getGscOverview**](#getgscoverview) | **GET** /v2/amicited/google-search-platform/overview | Get Gsc Overview|
|[**getGscPages**](#getgscpages) | **GET** /v2/amicited/google-search-platform/pages | Get Gsc Pages|
|[**getGscQueries**](#getgscqueries) | **GET** /v2/amicited/google-search-platform/queries | Get Gsc Queries|
|[**inspectGscUrl**](#inspectgscurl) | **POST** /v2/amicited/google-search-platform/url-inspection | Inspect Gsc Url|
|[**listGscSitemaps**](#listgscsitemaps) | **GET** /v2/amicited/google-search-platform/sitemaps | List Gsc Sitemaps|
|[**requestGscIndexing**](#requestgscindexing) | **POST** /v2/amicited/google-search-platform/indexing | Request Gsc Indexing|
|[**requestGscIndexingBatch**](#requestgscindexingbatch) | **POST** /v2/amicited/google-search-platform/indexing/batch | Request Gsc Indexing Batch|
|[**setGscAutoIndexing**](#setgscautoindexing) | **PATCH** /v2/amicited/google-search-platform/auto-indexing | Set Gsc Auto Indexing|
|[**submitGscSitemap**](#submitgscsitemap) | **POST** /v2/amicited/google-search-platform/sitemaps | Submit Gsc Sitemap|
|[**validateGscUrlSchema**](#validategscurlschema) | **POST** /v2/amicited/google-search-platform/schema-validation | Validate Gsc Url Schema|

# **deleteGscSitemap**
> { [key: string]: any; } deleteGscSitemap(gSCSitemapRequest)

Delete a sitemap from the mapped GSC property.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCSitemapRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCSitemapRequest: GSCSitemapRequest; //

const { status, data } = await apiInstance.deleteGscSitemap(
    gSCSitemapRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCSitemapRequest** | **GSCSitemapRequest**|  | |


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

# **getGscAdvancedReport**
> GSCAdvancedReportResponse getGscAdvancedReport()


### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let mode: 'branded' | 'multimodal' | 'hourly' | 'ai'; // (default to undefined)
let workspaceId: string; // (default to undefined)
let countries: Array<string>; // (optional) (default to undefined)
let devices: Array<'DESKTOP' | 'MOBILE' | 'TABLET'>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getGscAdvancedReport(
    domainId,
    startDate,
    endDate,
    mode,
    workspaceId,
    countries,
    devices
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **mode** | [**&#39;branded&#39; | &#39;multimodal&#39; | &#39;hourly&#39; | &#39;ai&#39;**]**Array<&#39;branded&#39; &#124; &#39;multimodal&#39; &#124; &#39;hourly&#39; &#124; &#39;ai&#39;>** |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **countries** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **devices** | **Array<&#39;DESKTOP&#39; &#124; &#39;MOBILE&#39; &#124; &#39;TABLET&#39;>** |  | (optional) defaults to undefined|


### Return type

**GSCAdvancedReportResponse**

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

# **getGscCountries**
> GSCGroupedResponse getGscCountries()

Return a filtered and sorted country-grain GSC report page.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscCountries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCGroupedResponse**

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

# **getGscCountryInsights**
> GSCCountryInsightsResponse getGscCountryInsights()

Return market insights, the country × device matrix and shop orders.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)

const { status, data } = await apiInstance.getGscCountryInsights(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|


### Return type

**GSCCountryInsightsResponse**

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

# **getGscDevices**
> GSCGroupedResponse getGscDevices()

Return a filtered and sorted device-grain GSC report page.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscDevices(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCGroupedResponse**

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

# **getGscDirectories**
> GSCGroupedResponse getGscDirectories()

Return the immediate child directories of `directory`, with their totals.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscDirectories(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCGroupedResponse**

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

# **getGscHourlyInsight**
> ResponseGetGscHourlyInsight getGscHourlyInsight()


### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let report: GscHourlyInsight; // (default to undefined)
let workspaceId: string; // (default to undefined)
let countries: Array<string>; // (optional) (default to undefined)
let devices: Array<'DESKTOP' | 'MOBILE' | 'TABLET'>; // (optional) (default to undefined)
let timezone: string; // (optional) (default to 'UTC')
let model: 'first_touch' | 'last_touch' | 'linear'; // (optional) (default to 'last_touch')
let windowHours: number; // (optional) (default to 24)

const { status, data } = await apiInstance.getGscHourlyInsight(
    domainId,
    startDate,
    endDate,
    report,
    workspaceId,
    countries,
    devices,
    timezone,
    model,
    windowHours
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **report** | **GscHourlyInsight** |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **countries** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **devices** | **Array<&#39;DESKTOP&#39; &#124; &#39;MOBILE&#39; &#124; &#39;TABLET&#39;>** |  | (optional) defaults to undefined|
| **timezone** | [**string**] |  | (optional) defaults to 'UTC'|
| **model** | [**&#39;first_touch&#39; | &#39;last_touch&#39; | &#39;linear&#39;**]**Array<&#39;first_touch&#39; &#124; &#39;last_touch&#39; &#124; &#39;linear&#39;>** |  | (optional) defaults to 'last_touch'|
| **windowHours** | [**number**] |  | (optional) defaults to 24|


### Return type

**ResponseGetGscHourlyInsight**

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

# **getGscIndexCoverage**
> GSCIndexCoverageResponse getGscIndexCoverage()

Return Google\'s index verdict for the property\'s busiest pages.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscIndexCoverage(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCIndexCoverageResponse**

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

# **getGscOverview**
> GSCOverviewResponse getGscOverview()

Return GSC totals and daily trends for current and comparison periods.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscOverview(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCOverviewResponse**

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

# **getGscPages**
> GSCGroupedResponse getGscPages()

Return a filtered and sorted page-grain GSC report page.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscPages(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCGroupedResponse**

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

# **getGscQueries**
> GSCGroupedResponse getGscQueries()

Return a filtered and sorted query-grain GSC report page.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let surface: GSCSurface; // (optional) (default to undefined)
let group: OrganicSearchGroup; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let page: string; // (optional) (default to undefined)
let query: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 0)
let positionMin: number; // (optional) (default to undefined)
let positionMax: number; // (optional) (default to undefined)
let sortBy: OrganicSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGscQueries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    surface,
    group,
    search,
    page,
    query,
    country,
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
| **surface** | **GSCSurface** |  | (optional) defaults to undefined|
| **group** | **OrganicSearchGroup** |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **page** | [**string**] |  | (optional) defaults to undefined|
| **query** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 0|
| **positionMin** | [**number**] |  | (optional) defaults to undefined|
| **positionMax** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **OrganicSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GSCGroupedResponse**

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

# **inspectGscUrl**
> { [key: string]: any; } inspectGscUrl(gSCURLInspectionRequest)

Inspect a URL live against the mapped GSC property.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCURLInspectionRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCURLInspectionRequest: GSCURLInspectionRequest; //

const { status, data } = await apiInstance.inspectGscUrl(
    gSCURLInspectionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCURLInspectionRequest** | **GSCURLInspectionRequest**|  | |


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

# **listGscSitemaps**
> GSCSitemapsResponse listGscSitemaps()

List live sitemaps for the mapped GSC property.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.listGscSitemaps(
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

**GSCSitemapsResponse**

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

# **requestGscIndexing**
> { [key: string]: any; } requestGscIndexing(gSCIndexingRequest)

Submit one URL notification to Google\'s Indexing API.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCIndexingRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCIndexingRequest: GSCIndexingRequest; //

const { status, data } = await apiInstance.requestGscIndexing(
    gSCIndexingRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCIndexingRequest** | **GSCIndexingRequest**|  | |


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

# **requestGscIndexingBatch**
> GSCBatchIndexingResponse requestGscIndexingBatch(gSCBatchIndexingRequest)

Submit a bounded URL notification batch to Google\'s Indexing API.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCBatchIndexingRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCBatchIndexingRequest: GSCBatchIndexingRequest; //

const { status, data } = await apiInstance.requestGscIndexingBatch(
    gSCBatchIndexingRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCBatchIndexingRequest** | **GSCBatchIndexingRequest**|  | |


### Return type

**GSCBatchIndexingResponse**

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

# **setGscAutoIndexing**
> AmICitedPlatformConnectionResponse setGscAutoIndexing(gSCSetAutoIndexingRequest)

Toggle automatic indexing of the domain\'s new and changed URLs.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCSetAutoIndexingRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCSetAutoIndexingRequest: GSCSetAutoIndexingRequest; //

const { status, data } = await apiInstance.setGscAutoIndexing(
    gSCSetAutoIndexingRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCSetAutoIndexingRequest** | **GSCSetAutoIndexingRequest**|  | |


### Return type

**AmICitedPlatformConnectionResponse**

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

# **submitGscSitemap**
> { [key: string]: any; } submitGscSitemap(gSCSitemapRequest)

Submit a sitemap to the mapped GSC property.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCSitemapRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCSitemapRequest: GSCSitemapRequest; //

const { status, data } = await apiInstance.submitGscSitemap(
    gSCSitemapRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCSitemapRequest** | **GSCSitemapRequest**|  | |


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

# **validateGscUrlSchema**
> { [key: string]: any; } validateGscUrlSchema(gSCURLInspectionRequest)

Read the structured data one URL of the mapped property publishes.

### Example

```typescript
import {
    AmICitedGoogleSearchConsoleApi,
    Configuration,
    GSCURLInspectionRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGoogleSearchConsoleApi(configuration);

let gSCURLInspectionRequest: GSCURLInspectionRequest; //

const { status, data } = await apiInstance.validateGscUrlSchema(
    gSCURLInspectionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **gSCURLInspectionRequest** | **GSCURLInspectionRequest**|  | |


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

