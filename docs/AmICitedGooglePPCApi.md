# AmICitedGooglePPCApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getGooglePpcCampaigns**](#getgoogleppccampaigns) | **GET** /v2/amicited/google-ppc-platform/campaigns | Get Google Ppc Campaigns|
|[**getGooglePpcCountries**](#getgoogleppccountries) | **GET** /v2/amicited/google-ppc-platform/countries | Get Google Ppc Countries|
|[**getGooglePpcDevices**](#getgoogleppcdevices) | **GET** /v2/amicited/google-ppc-platform/devices | Get Google Ppc Devices|
|[**getGooglePpcKeywordGraph**](#getgoogleppckeywordgraph) | **GET** /v2/amicited/google-ppc-platform/keyword-graph | Get Google Ppc Keyword Graph|
|[**getGooglePpcKeywords**](#getgoogleppckeywords) | **GET** /v2/amicited/google-ppc-platform/keywords | Get Google Ppc Keywords|
|[**getGooglePpcOverview**](#getgoogleppcoverview) | **GET** /v2/amicited/google-ppc-platform/overview | Get Google Ppc Overview|
|[**getGooglePpcSearchTerms**](#getgoogleppcsearchterms) | **GET** /v2/amicited/google-ppc-platform/search-terms | Get Google Ppc Search Terms|

# **getGooglePpcCampaigns**
> GooglePPCCampaignsResponse getGooglePpcCampaigns()

Return read-only campaign and ad-group rollups.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getGooglePpcCampaigns(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate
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


### Return type

**GooglePPCCampaignsResponse**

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

# **getGooglePpcCountries**
> GooglePPCBreakdownPageResponse getGooglePpcCountries()

Return paid metrics rolled up by country.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)
let adGroupId: string; // (optional) (default to undefined)
let status: string; // (optional) (default to undefined)
let minSpendMicros: number; // (optional) (default to 0)
let search: string; // (optional) (default to undefined)
let sortBy: PaidBreakdownSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGooglePpcCountries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    campaignId,
    adGroupId,
    status,
    minSpendMicros,
    search,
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|
| **adGroupId** | [**string**] |  | (optional) defaults to undefined|
| **status** | [**string**] |  | (optional) defaults to undefined|
| **minSpendMicros** | [**number**] |  | (optional) defaults to 0|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **PaidBreakdownSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GooglePPCBreakdownPageResponse**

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

# **getGooglePpcDevices**
> GooglePPCBreakdownPageResponse getGooglePpcDevices()

Return paid metrics rolled up by device.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)
let adGroupId: string; // (optional) (default to undefined)
let status: string; // (optional) (default to undefined)
let minSpendMicros: number; // (optional) (default to 0)
let search: string; // (optional) (default to undefined)
let sortBy: PaidBreakdownSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGooglePpcDevices(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    campaignId,
    adGroupId,
    status,
    minSpendMicros,
    search,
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|
| **adGroupId** | [**string**] |  | (optional) defaults to undefined|
| **status** | [**string**] |  | (optional) defaults to undefined|
| **minSpendMicros** | [**number**] |  | (optional) defaults to 0|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **PaidBreakdownSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GooglePPCBreakdownPageResponse**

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

# **getGooglePpcKeywordGraph**
> GooglePPCKeywordGraphResponse getGooglePpcKeywordGraph()

Return keywords and the search terms they matched, as a graph.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)
let adGroupId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getGooglePpcKeywordGraph(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    campaignId,
    adGroupId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|
| **adGroupId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**GooglePPCKeywordGraphResponse**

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

# **getGooglePpcKeywords**
> GooglePPCKeywordPageResponse getGooglePpcKeywords()

Return a server-filtered and sorted paid-keyword page.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)
let adGroupId: string; // (optional) (default to undefined)
let status: string; // (optional) (default to undefined)
let minSpendMicros: number; // (optional) (default to 0)
let search: string; // (optional) (default to undefined)
let sortBy: PaidKeywordSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGooglePpcKeywords(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    campaignId,
    adGroupId,
    status,
    minSpendMicros,
    search,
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|
| **adGroupId** | [**string**] |  | (optional) defaults to undefined|
| **status** | [**string**] |  | (optional) defaults to undefined|
| **minSpendMicros** | [**number**] |  | (optional) defaults to 0|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **PaidKeywordSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GooglePPCKeywordPageResponse**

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

# **getGooglePpcOverview**
> GooglePPCOverviewResponse getGooglePpcOverview()

Return Google PPC totals and daily trends.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getGooglePpcOverview(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate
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


### Return type

**GooglePPCOverviewResponse**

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

# **getGooglePpcSearchTerms**
> GooglePPCSearchTermPageResponse getGooglePpcSearchTerms()

Return a server-filtered and sorted paid search-term page.

### Example

```typescript
import {
    AmICitedGooglePPCApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGooglePPCApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let sortBy: PaidSearchTermSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getGooglePpcSearchTerms(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    search,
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
| **search** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **PaidSearchTermSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**GooglePPCSearchTermPageResponse**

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

