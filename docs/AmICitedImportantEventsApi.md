# AmICitedImportantEventsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getImportantEventCountries**](#getimportanteventcountries) | **GET** /v2/amicited/important-events/countries | Get Important Event Countries|
|[**getImportantEventImpact**](#getimportanteventimpact) | **GET** /v2/amicited/important-events/impact | Get Important Event Impact|
|[**getImportantEventImpactBatch**](#getimportanteventimpactbatch) | **GET** /v2/amicited/important-events/impact/batch | Get Important Event Impact Batch|
|[**getImportantEventImpactMetrics**](#getimportanteventimpactmetrics) | **GET** /v2/amicited/important-events/impact/metrics | Get Important Event Impact Metrics|
|[**getImportantEventProfile**](#getimportanteventprofile) | **GET** /v2/amicited/important-events/profile | Get Important Event Profile|
|[**getImportantEvents**](#getimportantevents) | **GET** /v2/amicited/important-events | Get Important Events|
|[**updateImportantEventProfile**](#updateimportanteventprofile) | **PUT** /v2/amicited/important-events/profile | Update Important Event Profile|

# **getImportantEventCountries**
> ImportantEventCountriesResponse getImportantEventCountries()

Return the Nager.Date supported-country catalog for the picker.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getImportantEventCountries(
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

**ImportantEventCountriesResponse**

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

# **getImportantEventImpact**
> ImportantEventImpactResponse getImportantEventImpact()

Return one event\'s associated change on one metric, over one window.  This is an association, not a causal verdict: ``status`` and ``reason`` say plainly when the comparison is not yet ready, not fully covered, or not measurable for the requested geography.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let eventKey: string; // (default to undefined)
let eventDate: string; // (default to undefined)
let metricKey: Array<string>; // (optional) (default to undefined)
let countryCode: string; // (optional) (default to undefined)
let geography: ImpactGeography; // (optional) (default to undefined)
let leadDays: number; // (optional) (default to undefined)
let afterDays: number; // (optional) (default to undefined)
let yoy: boolean; // (optional) (default to true)

const { status, data } = await apiInstance.getImportantEventImpact(
    workspaceId,
    domainId,
    eventKey,
    eventDate,
    metricKey,
    countryCode,
    geography,
    leadDays,
    afterDays,
    yoy
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **eventKey** | [**string**] |  | defaults to undefined|
| **eventDate** | [**string**] |  | defaults to undefined|
| **metricKey** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **countryCode** | [**string**] |  | (optional) defaults to undefined|
| **geography** | **ImpactGeography** |  | (optional) defaults to undefined|
| **leadDays** | [**number**] |  | (optional) defaults to undefined|
| **afterDays** | [**number**] |  | (optional) defaults to undefined|
| **yoy** | [**boolean**] |  | (optional) defaults to true|


### Return type

**ImportantEventImpactResponse**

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

# **getImportantEventImpactBatch**
> ImportantEventImpactBatchResponse getImportantEventImpactBatch()

Return every event\'s before/after association for one metric, in one pass.  For the report list and the calendar, not the full panel: one metric, kind-default windows, no year-over-year -- see the application service for the read-count bound this holds to.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let metricKey: string; // (default to undefined)
let countryCode: Array<string>; // (optional) (default to undefined)
let source: Array<ImportantEventSource>; // (optional) (default to undefined)
let includeSearchIncidents: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.getImportantEventImpactBatch(
    workspaceId,
    domainId,
    startDate,
    endDate,
    metricKey,
    countryCode,
    source,
    includeSearchIncidents
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **metricKey** | [**string**] |  | defaults to undefined|
| **countryCode** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **source** | **Array&lt;ImportantEventSource&gt;** |  | (optional) defaults to undefined|
| **includeSearchIncidents** | [**boolean**] |  | (optional) defaults to false|


### Return type

**ImportantEventImpactBatchResponse**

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

# **getImportantEventImpactMetrics**
> ImportantEventImpactMetricsResponse getImportantEventImpactMetrics()

Return the metrics this domain can measure event impact for.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getImportantEventImpactMetrics(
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

**ImportantEventImpactMetricsResponse**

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

# **getImportantEventProfile**
> AmICitedImportantEventProfileResponse getImportantEventProfile()

Return the domain\'s saved markets and alert settings, or the empty default.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getImportantEventProfile(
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

**AmICitedImportantEventProfileResponse**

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

# **getImportantEvents**
> ImportantEventsResponse getImportantEvents()

Return every public holiday and Google Search ranking update in the window.  Empty ``country_code`` is valid: Nager then contributes nothing and only Google\'s global feed (when requested) is read. ``partial=true`` marks a response where at least one requested slice came back stale or incomplete; a 503 means every requested slice failed outright.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let countryCode: Array<string>; // (optional) (default to undefined)
let subdivisionCode: Array<string>; // (optional) (default to undefined)
let source: Array<ImportantEventSource>; // (optional) (default to undefined)
let holidayType: Array<string>; // (optional) (default to undefined)
let nationalOnly: boolean; // (optional) (default to false)
let includeSearchIncidents: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.getImportantEvents(
    workspaceId,
    domainId,
    startDate,
    endDate,
    countryCode,
    subdivisionCode,
    source,
    holidayType,
    nationalOnly,
    includeSearchIncidents
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **countryCode** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **subdivisionCode** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **source** | **Array&lt;ImportantEventSource&gt;** |  | (optional) defaults to undefined|
| **holidayType** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **nationalOnly** | [**boolean**] |  | (optional) defaults to false|
| **includeSearchIncidents** | [**boolean**] |  | (optional) defaults to false|


### Return type

**ImportantEventsResponse**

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

# **updateImportantEventProfile**
> AmICitedImportantEventProfileResponse updateImportantEventProfile(amICitedImportantEventProfileUpdateRequest)

Save the domain\'s markets and alert settings.

### Example

```typescript
import {
    AmICitedImportantEventsApi,
    Configuration,
    AmICitedImportantEventProfileUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImportantEventsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Exact domain scope (default to undefined)
let amICitedImportantEventProfileUpdateRequest: AmICitedImportantEventProfileUpdateRequest; //

const { status, data } = await apiInstance.updateImportantEventProfile(
    workspaceId,
    domainId,
    amICitedImportantEventProfileUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedImportantEventProfileUpdateRequest** | **AmICitedImportantEventProfileUpdateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Exact domain scope | defaults to undefined|


### Return type

**AmICitedImportantEventProfileResponse**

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

