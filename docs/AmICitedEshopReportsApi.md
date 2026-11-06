# AmICitedEshopReportsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createEshopSegmentDefinition**](#createeshopsegmentdefinition) | **POST** /v2/amicited/eshop-reports/segments/definitions | Create Eshop Segment Definition|
|[**deleteEshopSegmentDefinition**](#deleteeshopsegmentdefinition) | **DELETE** /v2/amicited/eshop-reports/segments/definitions/{definition_id} | Delete Eshop Segment Definition|
|[**exportEshopSegmentCustomers**](#exporteshopsegmentcustomers) | **GET** /v2/amicited/eshop-reports/segment-customers/export | Export Eshop Segment Customers|
|[**getEshopAssortment**](#geteshopassortment) | **GET** /v2/amicited/eshop-reports/assortment | Get Eshop Assortment|
|[**getEshopCacRoas**](#geteshopcacroas) | **GET** /v2/amicited/eshop-reports/cac-roas | Get Eshop Cac Roas|
|[**getEshopCalendar**](#geteshopcalendar) | **GET** /v2/amicited/eshop-reports/calendar | Get Eshop Calendar|
|[**getEshopCockpit**](#geteshopcockpit) | **GET** /v2/amicited/eshop-reports/cockpit | Get Eshop Cockpit|
|[**getEshopCostMix**](#geteshopcostmix) | **GET** /v2/amicited/eshop-reports/cost-mix | Get Eshop Cost Mix|
|[**getEshopCrossSource**](#geteshopcrosssource) | **GET** /v2/amicited/eshop-reports/cross-source | Get Eshop Cross Source|
|[**getEshopCustomerDetail**](#geteshopcustomerdetail) | **GET** /v2/amicited/eshop-reports/customer-detail | Get Eshop Customer Detail|
|[**getEshopEntryProduct**](#geteshopentryproduct) | **GET** /v2/amicited/eshop-reports/entry-products | Get Eshop Entry Product|
|[**getEshopGeoProfitability**](#geteshopgeoprofitability) | **GET** /v2/amicited/eshop-reports/geo-profitability | Get Eshop Geo Profitability|
|[**getEshopGeography**](#geteshopgeography) | **GET** /v2/amicited/eshop-reports/geography | Get Eshop Geography|
|[**getEshopKpiDeck**](#geteshopkpideck) | **GET** /v2/amicited/eshop-reports/kpis | Get Eshop Kpi Deck|
|[**getEshopLedger**](#geteshopledger) | **GET** /v2/amicited/eshop-reports/ledger | Get Eshop Ledger|
|[**getEshopLtv**](#geteshopltv) | **GET** /v2/amicited/eshop-reports/ltv | Get Eshop Ltv|
|[**getEshopMarketingAds**](#geteshopmarketingads) | **GET** /v2/amicited/eshop-reports/marketing-ads | Get Eshop Marketing Ads|
|[**getEshopMaturation**](#geteshopmaturation) | **GET** /v2/amicited/eshop-reports/maturation | Get Eshop Maturation|
|[**getEshopMetrics**](#geteshopmetrics) | **GET** /v2/amicited/eshop-reports/metrics | Get Eshop Metrics|
|[**getEshopOperations**](#geteshopoperations) | **GET** /v2/amicited/eshop-reports/operations | Get Eshop Operations|
|[**getEshopOrderMix**](#geteshopordermix) | **GET** /v2/amicited/eshop-reports/order-mix | Get Eshop Order Mix|
|[**getEshopOverview**](#geteshopoverview) | **GET** /v2/amicited/eshop-reports/overview | Get Eshop Overview|
|[**getEshopPageEconomics**](#geteshoppageeconomics) | **GET** /v2/amicited/eshop-reports/page-economics | Get Eshop Page Economics|
|[**getEshopPreviews**](#geteshoppreviews) | **GET** /v2/amicited/eshop-reports/previews | Get Eshop Previews|
|[**getEshopProductAffinity**](#geteshopproductaffinity) | **GET** /v2/amicited/eshop-reports/product-affinity | Get Eshop Product Affinity|
|[**getEshopProductBundles**](#geteshopproductbundles) | **GET** /v2/amicited/eshop-reports/product-bundles | Get Eshop Product Bundles|
|[**getEshopProductDetail**](#geteshopproductdetail) | **GET** /v2/amicited/eshop-reports/product-detail | Get Eshop Product Detail|
|[**getEshopProductPriceSeries**](#geteshopproductpriceseries) | **GET** /v2/amicited/eshop-reports/products/price-series | Get Eshop Product Price Series|
|[**getEshopProducts**](#geteshopproducts) | **GET** /v2/amicited/eshop-reports/products | Get Eshop Products|
|[**getEshopReconciliation**](#geteshopreconciliation) | **GET** /v2/amicited/eshop-reports/reconciliation | Get Eshop Reconciliation|
|[**getEshopRepeat**](#geteshoprepeat) | **GET** /v2/amicited/eshop-reports/repeat | Get Eshop Repeat|
|[**getEshopReplenishment**](#geteshopreplenishment) | **GET** /v2/amicited/eshop-reports/segments/replenishment | Get Eshop Replenishment|
|[**getEshopRetention**](#geteshopretention) | **GET** /v2/amicited/eshop-reports/retention | Get Eshop Retention|
|[**getEshopSegmentCustomers**](#geteshopsegmentcustomers) | **GET** /v2/amicited/eshop-reports/segment-customers | Get Eshop Segment Customers|
|[**getEshopSegmentDefinitionCustomers**](#geteshopsegmentdefinitioncustomers) | **GET** /v2/amicited/eshop-reports/segments/definitions/{definition_id}/customers | Get Eshop Segment Definition Customers|
|[**getEshopSegmentTransitions**](#geteshopsegmenttransitions) | **GET** /v2/amicited/eshop-reports/segments/transitions | Get Eshop Segment Transitions|
|[**getEshopSegments**](#geteshopsegments) | **GET** /v2/amicited/eshop-reports/segments | Get Eshop Segments|
|[**getEshopSegmentsMatrix**](#geteshopsegmentsmatrix) | **GET** /v2/amicited/eshop-reports/segments/matrix | Get Eshop Segments Matrix|
|[**getEshopSeries**](#geteshopseries) | **GET** /v2/amicited/eshop-reports/series | Get Eshop Series|
|[**getEshopWeather**](#geteshopweather) | **GET** /v2/amicited/eshop-reports/weather | Get Eshop Weather|
|[**listEshopSegmentDefinitions**](#listeshopsegmentdefinitions) | **GET** /v2/amicited/eshop-reports/segments/definitions | List Eshop Segment Definitions|
|[**updateEshopSegmentDefinition**](#updateeshopsegmentdefinition) | **PATCH** /v2/amicited/eshop-reports/segments/definitions/{definition_id} | Update Eshop Segment Definition|

# **createEshopSegmentDefinition**
> AmICitedEshopSegmentDefinitionResponse createEshopSegmentDefinition(amICitedEshopSegmentDefinitionUpsertRequest)

Save a new definition, subject to credits and the plan\'s cap.  The rule is compiled to SQL before it is stored, so a rule that cannot be compiled fails on the request that wrote it rather than months later on somebody else\'s screen.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration,
    AmICitedEshopSegmentDefinitionUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopSegmentDefinitionUpsertRequest: AmICitedEshopSegmentDefinitionUpsertRequest; //

const { status, data } = await apiInstance.createEshopSegmentDefinition(
    workspaceId,
    domainId,
    amICitedEshopSegmentDefinitionUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopSegmentDefinitionUpsertRequest** | **AmICitedEshopSegmentDefinitionUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopSegmentDefinitionResponse**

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

# **deleteEshopSegmentDefinition**
> deleteEshopSegmentDefinition()

Delete one definition this domain owns.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let definitionId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.deleteEshopSegmentDefinition(
    definitionId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **definitionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **exportEshopSegmentCustomers**
> AmICitedEshopSegmentCustomersResponse exportEshopSegmentCustomers()

Return the whole segment as rows, exactly as the table shows them.  Capped at what one request can serve. On an anonymised shop the identity columns carry the mask and the rest of the row is unchanged -- what a customer ordered and how often they return is an analysis either way.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let segment: string; //One segment, or every customer when omitted (optional) (default to undefined)
let sort: string; //Customer column to order by (optional) (default to 'monetary')
let descending: boolean; //Largest or most recent first (optional) (default to true)
let segmentBy: SegmentAxis; //Which axis `segment` is a bucket of -- the same axis the segments report was read with, so the file matches the segment the reader was looking at when they asked for it. (optional) (default to undefined)

const { status, data } = await apiInstance.exportEshopSegmentCustomers(
    workspaceId,
    domainId,
    segment,
    sort,
    descending,
    segmentBy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **segment** | [**string**] | One segment, or every customer when omitted | (optional) defaults to undefined|
| **sort** | [**string**] | Customer column to order by | (optional) defaults to 'monetary'|
| **descending** | [**boolean**] | Largest or most recent first | (optional) defaults to true|
| **segmentBy** | **SegmentAxis** | Which axis &#x60;segment&#x60; is a bucket of -- the same axis the segments report was read with, so the file matches the segment the reader was looking at when they asked for it. | (optional) defaults to undefined|


### Return type

**AmICitedEshopSegmentCustomersResponse**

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

# **getEshopAssortment**
> AmICitedEshopAssortmentResponse getEshopAssortment()

Return how few products carry the range, and what sells beside them.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopAssortment(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopAssortmentResponse**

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

# **getEshopCacRoas**
> AmICitedEshopCacRoasResponse getEshopCacRoas()

Return campaign economics using shop orders or GA4 conversions.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let model: 'first_touch' | 'last_touch' | 'linear'; //Supported attribution model (optional) (default to 'last_touch')
let revenueBasis: 'shop' | 'ga4_transactions' | 'ga4_events'; //Shop orders, GA4 transactions, or GA4 key events. Omit to use shop orders when connected, otherwise GA4 transactions when present, otherwise GA4 key events. (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopCacRoas(
    workspaceId,
    domainId,
    startDate,
    endDate,
    model,
    revenueBasis
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **model** | [**&#39;first_touch&#39; | &#39;last_touch&#39; | &#39;linear&#39;**]**Array<&#39;first_touch&#39; &#124; &#39;last_touch&#39; &#124; &#39;linear&#39;>** | Supported attribution model | (optional) defaults to 'last_touch'|
| **revenueBasis** | [**&#39;shop&#39; | &#39;ga4_transactions&#39; | &#39;ga4_events&#39;**]**Array<&#39;shop&#39; &#124; &#39;ga4_transactions&#39; &#124; &#39;ga4_events&#39;>** | Shop orders, GA4 transactions, or GA4 key events. Omit to use shop orders when connected, otherwise GA4 transactions when present, otherwise GA4 key events. | (optional) defaults to undefined|


### Return type

**AmICitedEshopCacRoasResponse**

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

# **getEshopCalendar**
> AmICitedEshopCalendarResponse getEshopCalendar()

Return when the shop sells, normalized by how often each slot occurred.  A sixty-five day range holds nine Mondays and eight Sundays, so ranking raw weekday totals measures the calendar rather than the business.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let orderCohort: 'all' | 'first' | 'recurring'; //Include all, first, or recurring customer orders (optional) (default to 'all')

const { status, data } = await apiInstance.getEshopCalendar(
    workspaceId,
    domainId,
    startDate,
    endDate,
    orderCohort
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **orderCohort** | [**&#39;all&#39; | &#39;first&#39; | &#39;recurring&#39;**]**Array<&#39;all&#39; &#124; &#39;first&#39; &#124; &#39;recurring&#39;>** | Include all, first, or recurring customer orders | (optional) defaults to 'all'|


### Return type

**AmICitedEshopCalendarResponse**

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

# **getEshopCockpit**
> AmICitedEshopCockpitResponse getEshopCockpit()

Return what moved profit over thirty days, and what to do next.  ``today`` is supplied rather than taken from the server clock, so the answer a user sees matches the date their own screen is showing.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let today: string; //The day the thirty-day window ends (default to undefined)

const { status, data } = await apiInstance.getEshopCockpit(
    workspaceId,
    domainId,
    today
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **today** | [**string**] | The day the thirty-day window ends | defaults to undefined|


### Return type

**AmICitedEshopCockpitResponse**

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

# **getEshopCostMix**
> AmICitedEshopCostMixResponse getEshopCostMix()

Return the contribution ladder and how each cost moves with it.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopCostMix(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedEshopCostMixResponse**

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

# **getEshopCrossSource**
> AmICitedEshopCrossSourceResponse getEshopCrossSource()

Return four reports that join shop, ads and organic measurements.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopCrossSource(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopCrossSourceResponse**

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

# **getEshopCustomerDetail**
> AmICitedEshopCustomerDetailResponse getEshopCustomerDetail()

Return one customer\'s whole story: who they are, and where they stand.  No date range: this is a lifetime view, because a customer\'s last order is routinely older than any window the header offers.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let customerKey: string; //The customer\'s pseudonym -- an HMAC of the email (default to undefined)
let orderLimit: number; //Orders per page (optional) (default to 200)
let orderOffset: number; //Orders to skip (optional) (default to 0)
let productLimit: number; //Products per page (optional) (default to 50)
let productOffset: number; //Products to skip (optional) (default to 0)

const { status, data } = await apiInstance.getEshopCustomerDetail(
    workspaceId,
    domainId,
    customerKey,
    orderLimit,
    orderOffset,
    productLimit,
    productOffset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **customerKey** | [**string**] | The customer\&#39;s pseudonym -- an HMAC of the email | defaults to undefined|
| **orderLimit** | [**number**] | Orders per page | (optional) defaults to 200|
| **orderOffset** | [**number**] | Orders to skip | (optional) defaults to 0|
| **productLimit** | [**number**] | Products per page | (optional) defaults to 50|
| **productOffset** | [**number**] | Products to skip | (optional) defaults to 0|


### Return type

**AmICitedEshopCustomerDetailResponse**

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

# **getEshopEntryProduct**
> AmICitedEshopEntryProductResponse getEshopEntryProduct()

Return which first purchase turns a buyer into a repeat buyer.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopEntryProduct(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopEntryProductResponse**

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

# **getEshopGeoProfitability**
> AmICitedEshopGeoProfitabilityResponse getEshopGeoProfitability()

Return what each market keeps, not only what it sells.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopGeoProfitability(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopGeoProfitabilityResponse**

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

# **getEshopGeography**
> AmICitedEshopGeographyResponse getEshopGeography()

Return revenue and contribution by market.  Markets below the order threshold come back without ratios rather than with unreliable ones: a country with nine orders shows a spectacular or a catastrophic margin, and neither is about the country.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopGeography(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopGeographyResponse**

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

# **getEshopKpiDeck**
> AmICitedEshopKpiDeckResponse getEshopKpiDeck()

Return the executive KPI deck for one window against its baseline.  The baseline is supplied rather than derived: the three offsets the deck offers are calendar arithmetic the client already does to label the control, and computing them twice is how the label and the data drift apart.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopKpiDeck(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedEshopKpiDeckResponse**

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

# **getEshopLedger**
> AmICitedEshopLedgerResponse getEshopLedger()

Return one page of the daily profit-and-loss ledger.  Sorted and paged in the warehouse rather than in the client, so a three-year window costs the same screen of rows as a one-month one.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let sortColumn: string; //Ledger column to order by (optional) (default to 'date')
let descending: boolean; //Newest or largest first (optional) (default to true)
let pageSize: number; //Days per page (optional) (default to 50)
let offset: number; //Days to skip (optional) (default to 0)

const { status, data } = await apiInstance.getEshopLedger(
    workspaceId,
    domainId,
    startDate,
    endDate,
    sortColumn,
    descending,
    pageSize,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **sortColumn** | [**string**] | Ledger column to order by | (optional) defaults to 'date'|
| **descending** | [**boolean**] | Newest or largest first | (optional) defaults to true|
| **pageSize** | [**number**] | Days per page | (optional) defaults to 50|
| **offset** | [**number**] | Days to skip | (optional) defaults to 0|


### Return type

**AmICitedEshopLedgerResponse**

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

# **getEshopLtv**
> AmICitedEshopLtvResponse getEshopLtv()

Return what a customer is worth, now and by the month they arrived.  The dates choose which acquisition months are charted. They never limit how much of a customer\'s life is counted: a customer acquired inside the window is worth everything they have ever spent, or every cohort\'s value would shrink as the reader narrowed the dates.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopLtv(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopLtvResponse**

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

# **getEshopMarketingAds**
> AmICitedEshopMarketingAdsResponse getEshopMarketingAds()

Return ad delivery, efficiency, and spend effectiveness.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopMarketingAds(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedEshopMarketingAdsResponse**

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

# **getEshopMaturation**
> AmICitedEshopMaturationResponse getEshopMaturation()

Return how long each day in the window took to pay for itself.  The ledger books a day one day later; this reads the same day again with every later order of the customers it acquired attributed back. The two are different questions about the same euros and must never be added together.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopMaturation(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopMaturationResponse**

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

# **getEshopMetrics**
> AmICitedEshopMetricLibraryResponse getEshopMetrics()

Return executive tiles and the grouped library for the selected window.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopMetrics(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedEshopMetricLibraryResponse**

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

# **getEshopOperations**
> AmICitedEshopOperationsResponse getEshopOperations()

Return how much of the reported margin is measured rather than assumed.  The work list of products without a mapped cost comes back complete rather than truncated: it is what a customer works through, and a list that stops at twenty reads as finished when it is not.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopOperations(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopOperationsResponse**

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

# **getEshopOrderMix**
> AmICitedEshopOrderMixResponse getEshopOrderMix()

Return how orders divide by status, buyer type, payment and carrier.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopOrderMix(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedEshopOrderMixResponse**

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

# **getEshopOverview**
> AmICitedEshopOverviewResponse getEshopOverview()

Report what this domain\'s eshop reports can show, and what is missing.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getEshopOverview(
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

**AmICitedEshopOverviewResponse**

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

# **getEshopPageEconomics**
> AmICitedEshopPageEconomicsResponse getEshopPageEconomics()

Return what each page cost to advertise against what its products earned.  Not attribution: a visitor can arrive on one page\'s ad and buy something else. The report pairs spend on a page with revenue from the products that live on it, and says so where it is read.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopPageEconomics(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopPageEconomicsResponse**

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

# **getEshopPreviews**
> AmICitedEshopPreviewsResponse getEshopPreviews()

Return the small shapes the report directory\'s cards draw.  One request for the whole page. Each card loading the report it links to would scan the warehouse a dozen times to draw thumbnails, on a page whose purpose is helping someone choose which report to open.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopPreviews(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopPreviewsResponse**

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

# **getEshopProductAffinity**
> AmICitedEshopProductAffinityResponse getEshopProductAffinity()

Return what this product\'s customers are worth, and what follows.  No date range, like the customer\'s page above: the pairs this reports on -- bought in March, returned in September -- do not fit inside the header\'s window.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let productKey: string; //The product\'s resolved identity (default to undefined)

const { status, data } = await apiInstance.getEshopProductAffinity(
    workspaceId,
    domainId,
    productKey
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **productKey** | [**string**] | The product\&#39;s resolved identity | defaults to undefined|


### Return type

**AmICitedEshopProductAffinityResponse**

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

# **getEshopProductBundles**
> AmICitedEshopProductBundleResponse getEshopProductBundles()

Return which products share a basket, and which pairings are real.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let minBaskets: number; //Orders a combination must have been bought together in before its lift is reported. Defaults to 3. A count rather than a share of baskets: the reliability of a lift depends on how many co-occurrences were observed, and a share of a wide catalogue\'s baskets is unreachable by any pairing, which made the report permanently empty for those shops. (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopProductBundles(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    minBaskets
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **minBaskets** | [**number**] | Orders a combination must have been bought together in before its lift is reported. Defaults to 3. A count rather than a share of baskets: the reliability of a lift depends on how many co-occurrences were observed, and a share of a wide catalogue\&#39;s baskets is unreachable by any pairing, which made the report permanently empty for those shops. | (optional) defaults to undefined|


### Return type

**AmICitedEshopProductBundleResponse**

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

# **getEshopProductDetail**
> AmICitedEshopProductDetailResponse getEshopProductDetail()

Return one product\'s story: what it sold, at what price, at what cost.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let productKey: string; //The product\'s resolved identity (default to undefined)

const { status, data } = await apiInstance.getEshopProductDetail(
    workspaceId,
    domainId,
    startDate,
    endDate,
    productKey
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **productKey** | [**string**] | The product\&#39;s resolved identity | defaults to undefined|


### Return type

**AmICitedEshopProductDetailResponse**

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

# **getEshopProductPriceSeries**
> AmICitedEshopProductPriceSeriesResponse getEshopProductPriceSeries()

Return every product\'s achieved unit price, day by day.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopProductPriceSeries(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopProductPriceSeriesResponse**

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

# **getEshopProducts**
> AmICitedEshopProductsResponse getEshopProducts()

Return a filtered and bounded page of product performance.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let pageSize: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let search: string; // (optional) (default to '')
let category: string; // (optional) (default to '')
let brand: string; // (optional) (default to '')
let shown: 'all' | 'listed' | 'unsold'; // (optional) (default to 'all')
let sort: 'revenue_net_micros' | 'units' | 'contribution_micros' | 'orders' | 'stock_quantity'; // (optional) (default to 'revenue_net_micros')

const { status, data } = await apiInstance.getEshopProducts(
    workspaceId,
    domainId,
    startDate,
    endDate,
    pageSize,
    offset,
    search,
    category,
    brand,
    shown,
    sort
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **pageSize** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **search** | [**string**] |  | (optional) defaults to ''|
| **category** | [**string**] |  | (optional) defaults to ''|
| **brand** | [**string**] |  | (optional) defaults to ''|
| **shown** | [**&#39;all&#39; | &#39;listed&#39; | &#39;unsold&#39;**]**Array<&#39;all&#39; &#124; &#39;listed&#39; &#124; &#39;unsold&#39;>** |  | (optional) defaults to 'all'|
| **sort** | [**&#39;revenue_net_micros&#39; | &#39;units&#39; | &#39;contribution_micros&#39; | &#39;orders&#39; | &#39;stock_quantity&#39;**]**Array<&#39;revenue_net_micros&#39; &#124; &#39;units&#39; &#124; &#39;contribution_micros&#39; &#124; &#39;orders&#39; &#124; &#39;stock_quantity&#39;>** |  | (optional) defaults to 'revenue_net_micros'|


### Return type

**AmICitedEshopProductsResponse**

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

# **getEshopReconciliation**
> AmICitedEshopReconciliationResponse getEshopReconciliation()

Return per-currency shop money and per-channel purchase traceability.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopReconciliation(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopReconciliationResponse**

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

# **getEshopRepeat**
> AmICitedEshopRepeatResponse getEshopRepeat()

Return how often customers come back, and how long they take.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let includeFollowUps: boolean; //Count orders placed the same or the next day after the previous one as repeat purchases (optional) (default to false)

const { status, data } = await apiInstance.getEshopRepeat(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    includeFollowUps
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **includeFollowUps** | [**boolean**] | Count orders placed the same or the next day after the previous one as repeat purchases | (optional) defaults to false|


### Return type

**AmICitedEshopRepeatResponse**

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

# **getEshopReplenishment**
> AmICitedEshopReplenishmentResponse getEshopReplenishment()

Return which customers are due to reorder a specific product now.  By their own cadence, not a shop-wide one: the interval that says a customer is due is the mean of their own gaps for that product.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getEshopReplenishment(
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

**AmICitedEshopReplenishmentResponse**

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

# **getEshopRetention**
> AmICitedEshopRetentionResponse getEshopRetention()

Return cohort retention, the segment mix, and the top customers.  The range selects which *cohorts* are shown, not which of their months: a cohort acquired in May keeps its whole curve however the window is drawn.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopRetention(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopRetentionResponse**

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

# **getEshopSegmentCustomers**
> AmICitedEshopSegmentCustomersResponse getEshopSegmentCustomers()

Return one page of a segment\'s customers.  Paged in the warehouse: a segment of a real shop is thousands of rows, and the table shows fifty of them.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let segment: string; //One segment, or every customer when omitted (optional) (default to undefined)
let sort: string; //Customer column to order by (optional) (default to 'monetary')
let descending: boolean; //Largest or most recent first (optional) (default to true)
let limit: number; //Customers per page (optional) (default to 50)
let offset: number; //Customers to skip (optional) (default to 0)
let segmentBy: SegmentAxis; //Which axis `segment` is a bucket of -- the same axis the segments report was read with, so this drills into the bucket the reader clicked rather than the mart\'s raw RFM column. (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopSegmentCustomers(
    workspaceId,
    domainId,
    segment,
    sort,
    descending,
    limit,
    offset,
    segmentBy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **segment** | [**string**] | One segment, or every customer when omitted | (optional) defaults to undefined|
| **sort** | [**string**] | Customer column to order by | (optional) defaults to 'monetary'|
| **descending** | [**boolean**] | Largest or most recent first | (optional) defaults to true|
| **limit** | [**number**] | Customers per page | (optional) defaults to 50|
| **offset** | [**number**] | Customers to skip | (optional) defaults to 0|
| **segmentBy** | **SegmentAxis** | Which axis &#x60;segment&#x60; is a bucket of -- the same axis the segments report was read with, so this drills into the bucket the reader clicked rather than the mart\&#39;s raw RFM column. | (optional) defaults to undefined|


### Return type

**AmICitedEshopSegmentCustomersResponse**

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

# **getEshopSegmentDefinitionCustomers**
> AmICitedEshopSegmentDefinitionCustomersResponse getEshopSegmentDefinitionCustomers()

Return one page of the customers a saved definition matches now.  The missing half of the builder: saving a definition only proves its rule compiles, this is what actually runs it. Paged exactly like ``/segment-customers``, and for the same reason -- a real shop\'s match set is thousands of rows, and the page shows fifty.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let definitionId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let sort: string; //Customer column to order by (optional) (default to 'monetary')
let descending: boolean; //Largest or most recent first (optional) (default to true)
let limit: number; //Customers per page (optional) (default to 50)
let offset: number; //Customers to skip (optional) (default to 0)

const { status, data } = await apiInstance.getEshopSegmentDefinitionCustomers(
    definitionId,
    workspaceId,
    domainId,
    sort,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **definitionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **sort** | [**string**] | Customer column to order by | (optional) defaults to 'monetary'|
| **descending** | [**boolean**] | Largest or most recent first | (optional) defaults to true|
| **limit** | [**number**] | Customers per page | (optional) defaults to 50|
| **offset** | [**number**] | Customers to skip | (optional) defaults to 0|


### Return type

**AmICitedEshopSegmentDefinitionCustomersResponse**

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

# **getEshopSegmentTransitions**
> AmICitedEshopSegmentTransitionsResponse getEshopSegmentTransitions()

Return how many customers moved from which bucket to which.  The customer segment mart is a single whole-table snapshot, so reading it twice would give the same answer twice. Both ends are recomputed from the day mart instead, each against the shop\'s own boundary as of its own date; the response carries both boundaries so a reader can tell movement from the ruler drifting.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let asOfBefore: string; //The comparison date. Every customer\'s earlier bucket is recomputed as it stood on this day -- a date, not the start of a window, because a bucket is a state a customer is in rather than something that happens over a period. (default to undefined)
let asOfAfter: string; //The current date, recomputed the same way. Must fall after the comparison date, or the matrix would read backwards. (default to undefined)
let segmentBy: SegmentAxis; //Which axis both ends are cut on -- the same axis on both sides, because a move between two different vocabularies is not a move. An unknown value is rejected rather than falling back to rfm. (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopSegmentTransitions(
    workspaceId,
    domainId,
    asOfBefore,
    asOfAfter,
    segmentBy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **asOfBefore** | [**string**] | The comparison date. Every customer\&#39;s earlier bucket is recomputed as it stood on this day -- a date, not the start of a window, because a bucket is a state a customer is in rather than something that happens over a period. | defaults to undefined|
| **asOfAfter** | [**string**] | The current date, recomputed the same way. Must fall after the comparison date, or the matrix would read backwards. | defaults to undefined|
| **segmentBy** | **SegmentAxis** | Which axis both ends are cut on -- the same axis on both sides, because a move between two different vocabularies is not a move. An unknown value is rejected rather than falling back to rfm. | (optional) defaults to undefined|


### Return type

**AmICitedEshopSegmentTransitionsResponse**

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

# **getEshopSegments**
> AmICitedEshopSegmentsResponse getEshopSegments()

Return segment economics and the campaign plan they imply.  The window scopes which customers count and what they were worth in it, not what a segment means: the label is the one a customer holds now, because a champion is a champion on the strength of their whole history. So this answers \"of the people I would call loyal, who bought from me in this period, and what were they worth then\".

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let segmentBy: SegmentAxis; //Which axis cuts the customer base into segments -- changes both the labels this response returns and which bucket the segment-customers drill-down filters on. An unknown value is rejected rather than silently falling back to rfm. (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopSegments(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    segmentBy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **segmentBy** | **SegmentAxis** | Which axis cuts the customer base into segments -- changes both the labels this response returns and which bucket the segment-customers drill-down filters on. An unknown value is rejected rather than silently falling back to rfm. | (optional) defaults to undefined|


### Return type

**AmICitedEshopSegmentsResponse**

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

# **getEshopSegmentsMatrix**
> AmICitedEshopSegmentMatrixResponse getEshopSegmentsMatrix()

Return one axis\'s buckets crossed with another\'s, over the window.  Crossing an axis with itself is refused rather than answered: every customer would land on the diagonal by construction, so the off-diagonal cells would read as empty for a structural reason rather than because nobody falls in them. Checked here, before the query module is reached, so the statement is never built for a question that has no answer.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let splitBy: SegmentAxis; //The axis whose buckets form the columns (default to undefined)
let segmentBy: SegmentAxis; //The axis whose buckets form the rows (optional) (default to undefined)

const { status, data } = await apiInstance.getEshopSegmentsMatrix(
    workspaceId,
    domainId,
    startDate,
    endDate,
    splitBy,
    segmentBy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **splitBy** | **SegmentAxis** | The axis whose buckets form the columns | defaults to undefined|
| **segmentBy** | **SegmentAxis** | The axis whose buckets form the rows | (optional) defaults to undefined|


### Return type

**AmICitedEshopSegmentMatrixResponse**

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

# **getEshopSeries**
> AmICitedEshopLedgerResponse getEshopSeries()

Return the window\'s daily series, in date order, for the charts.  Unpaged where the ledger is paged: a trend drawn from one page of a sorted table is a line through fifty arbitrary days.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopSeries(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopLedgerResponse**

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

# **getEshopWeather**
> AmICitedEshopWeatherResponse getEshopWeather()

Return what the weather did to trade over the shop\'s busiest market.  Every figure is measured against the same weekday\'s average, because a shop\'s week is a stronger rhythm than its weather and rain that fell on Mondays would otherwise report whatever Mondays cost anyway.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopWeather(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedEshopWeatherResponse**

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

# **listEshopSegmentDefinitions**
> AmICitedEshopSegmentDefinitionListResponse listEshopSegmentDefinitions()

Return a domain\'s saved definitions and the vocabulary a new one may use.  The field list rides along with the definitions rather than sitting on an endpoint of its own: the builder screen needs both to render at all, and a second round trip is a second way for the two to disagree about which fields exist.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopSegmentDefinitions(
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

**AmICitedEshopSegmentDefinitionListResponse**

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

# **updateEshopSegmentDefinition**
> AmICitedEshopSegmentDefinitionResponse updateEshopSegmentDefinition(amICitedEshopSegmentDefinitionUpsertRequest)

Replace one definition this domain already owns.  Which resource is written comes from the path alone. A body id is a second place to say it, and the two disagreeing is how an edit lands on somebody else\'s row.

### Example

```typescript
import {
    AmICitedEshopReportsApi,
    Configuration,
    AmICitedEshopSegmentDefinitionUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopReportsApi(configuration);

let definitionId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopSegmentDefinitionUpsertRequest: AmICitedEshopSegmentDefinitionUpsertRequest; //

const { status, data } = await apiInstance.updateEshopSegmentDefinition(
    definitionId,
    workspaceId,
    domainId,
    amICitedEshopSegmentDefinitionUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopSegmentDefinitionUpsertRequest** | **AmICitedEshopSegmentDefinitionUpsertRequest**|  | |
| **definitionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopSegmentDefinitionResponse**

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

