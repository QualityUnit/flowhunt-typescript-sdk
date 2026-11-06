# AmICitedGA4ReportsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAcquisitionQueries**](#getacquisitionqueries) | **GET** /v2/amicited/ga4-reports/acquisition-revenue/queries | Get Acquisition Queries|
|[**getAcquisitionRevenue**](#getacquisitionrevenue) | **GET** /v2/amicited/ga4-reports/acquisition-revenue | Get Acquisition Revenue|
|[**getCampaignPerformanceTimeSeries**](#getcampaignperformancetimeseries) | **GET** /v2/amicited/ga4-reports/campaign-performance/time-series | Get Campaign Performance Time Series|
|[**getConversionsLocationTimeSeries**](#getconversionslocationtimeseries) | **GET** /v2/amicited/ga4-reports/conversions-location/time-series | Get Conversions Location Time Series|
|[**getGa4Attribution**](#getga4attribution) | **GET** /v2/amicited/ga4-reports/attribution | Get Ga4 Attribution|
|[**getGa4CampaignPerformance**](#getga4campaignperformance) | **GET** /v2/amicited/ga4-reports/campaign-performance | Get Ga4 Campaign Performance|
|[**getGa4ConversionsLocation**](#getga4conversionslocation) | **GET** /v2/amicited/ga4-reports/conversions-location | Get Ga4 Conversions Location|
|[**getGa4LandingPages**](#getga4landingpages) | **GET** /v2/amicited/ga4-reports/landing-pages | Get Ga4 Landing Pages|
|[**getLandingPageTimeSeries**](#getlandingpagetimeseries) | **GET** /v2/amicited/ga4-reports/landing-pages/time-series | Get Landing Page Time Series|

# **getAcquisitionQueries**
> AmICitedGA4AcquisitionQueriesResponse getAcquisitionQueries()

Return organic queries carrying their share of acquisition value.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let outcomeWindowDays: 30 | 60 | 90; // (optional) (default to 90)
let pages: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getAcquisitionQueries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    outcomeWindowDays,
    pages
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **outcomeWindowDays** | [**30 | 60 | 90**]**Array<30 &#124; 60 &#124; 90>** |  | (optional) defaults to 90|
| **pages** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedGA4AcquisitionQueriesResponse**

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

# **getAcquisitionRevenue**
> AmICitedGA4AcquisitionRevenueResponse getAcquisitionRevenue()

Return entry URLs ranked by what their acquired visitors bought.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let outcomeWindowDays: 30 | 60 | 90; // (optional) (default to 90)
let channels: Array<string>; // (optional) (default to undefined)
let pages: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getAcquisitionRevenue(
    workspaceId,
    domainId,
    startDate,
    endDate,
    outcomeWindowDays,
    channels,
    pages
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **outcomeWindowDays** | [**30 | 60 | 90**]**Array<30 &#124; 60 &#124; 90>** |  | (optional) defaults to 90|
| **channels** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **pages** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedGA4AcquisitionRevenueResponse**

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

# **getCampaignPerformanceTimeSeries**
> AmICitedGA4CampaignPerformanceTimeSeriesResponse getCampaignPerformanceTimeSeries()

Return daily, reporting-currency campaign performance figures.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let campaignIds: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getCampaignPerformanceTimeSeries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    campaignIds
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **campaignIds** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedGA4CampaignPerformanceTimeSeriesResponse**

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

# **getConversionsLocationTimeSeries**
> AmICitedGA4ConversionsLocationTimeSeriesResponse getConversionsLocationTimeSeries()

Return daily, reporting-currency conversion-location figures.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let countryCodes: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getConversionsLocationTimeSeries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    countryCodes
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **countryCodes** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedGA4ConversionsLocationTimeSeriesResponse**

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

# **getGa4Attribution**
> AmICitedGA4ReportResponse getGa4Attribution()

Return one partition-bounded GA4 summary report.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let model: 'first_touch' | 'last_touch' | 'linear'; // (optional) (default to 'last_touch')

const { status, data } = await apiInstance.getGa4Attribution(
    workspaceId,
    domainId,
    startDate,
    endDate,
    model
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **model** | [**&#39;first_touch&#39; | &#39;last_touch&#39; | &#39;linear&#39;**]**Array<&#39;first_touch&#39; &#124; &#39;last_touch&#39; &#124; &#39;linear&#39;>** |  | (optional) defaults to 'last_touch'|


### Return type

**AmICitedGA4ReportResponse**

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

# **getGa4CampaignPerformance**
> AmICitedGA4ReportResponse getGa4CampaignPerformance()

Return one partition-bounded GA4 summary report.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let model: 'first_touch' | 'last_touch' | 'linear'; // (optional) (default to 'last_touch')

const { status, data } = await apiInstance.getGa4CampaignPerformance(
    workspaceId,
    domainId,
    startDate,
    endDate,
    model
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **model** | [**&#39;first_touch&#39; | &#39;last_touch&#39; | &#39;linear&#39;**]**Array<&#39;first_touch&#39; &#124; &#39;last_touch&#39; &#124; &#39;linear&#39;>** |  | (optional) defaults to 'last_touch'|


### Return type

**AmICitedGA4ReportResponse**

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

# **getGa4ConversionsLocation**
> AmICitedGA4ReportResponse getGa4ConversionsLocation()

Return one partition-bounded GA4 summary report.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let model: 'first_touch' | 'last_touch' | 'linear'; // (optional) (default to 'last_touch')

const { status, data } = await apiInstance.getGa4ConversionsLocation(
    workspaceId,
    domainId,
    startDate,
    endDate,
    model
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **model** | [**&#39;first_touch&#39; | &#39;last_touch&#39; | &#39;linear&#39;**]**Array<&#39;first_touch&#39; &#124; &#39;last_touch&#39; &#124; &#39;linear&#39;>** |  | (optional) defaults to 'last_touch'|


### Return type

**AmICitedGA4ReportResponse**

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

# **getGa4LandingPages**
> AmICitedGA4ReportResponse getGa4LandingPages()

Return one partition-bounded GA4 summary report.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let model: 'first_touch' | 'last_touch' | 'linear'; // (optional) (default to 'last_touch')

const { status, data } = await apiInstance.getGa4LandingPages(
    workspaceId,
    domainId,
    startDate,
    endDate,
    model
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **model** | [**&#39;first_touch&#39; | &#39;last_touch&#39; | &#39;linear&#39;**]**Array<&#39;first_touch&#39; &#124; &#39;last_touch&#39; &#124; &#39;linear&#39;>** |  | (optional) defaults to 'last_touch'|


### Return type

**AmICitedGA4ReportResponse**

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

# **getLandingPageTimeSeries**
> AmICitedGA4LandingPageTimeSeriesResponse getLandingPageTimeSeries()

Return daily, reporting-currency landing-page figures.

### Example

```typescript
import {
    AmICitedGA4ReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4ReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let pages: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getLandingPageTimeSeries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    pages
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **pages** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedGA4LandingPageTimeSeriesResponse**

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

