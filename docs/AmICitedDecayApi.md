# AmICitedDecayApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getDecayAttribution**](#getdecayattribution) | **GET** /v2/amicited/decay/attribution | Get Decay Attribution|

# **getDecayAttribution**
> AmICitedDecayResponse getDecayAttribution()

Split each row\'s click change into position, demand and click-through.  Every decomposed row\'s components sum exactly to its click delta, and the site totals sum exactly to the site\'s, with the new, lost and unattributed clicks reported as their own lines rather than absorbed. Expected click-through comes from this workspace\'s own fitted curve, one snapshot applied to both periods; a workspace with no fit gets demand against the total click-through change and is told so. Incomparable periods are refused with a 400 rather than answered.

### Example

```typescript
import {
    AmICitedDecayApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDecayApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let currentStart: string; // (default to undefined)
let currentEnd: string; // (default to undefined)
let priorStart: string; // (default to undefined)
let priorEnd: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let altitude: DecayAltitude; // (optional) (default to undefined)
let direction: DecayDirection; // (optional) (default to undefined)
let minImpressions: number; // (optional) (default to 100)
let minAbsDeltaClicks: number; // (optional) (default to 0)
let sortBy: DecaySort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getDecayAttribution(
    workspaceId,
    domainId,
    currentStart,
    currentEnd,
    priorStart,
    priorEnd,
    filter,
    altitude,
    direction,
    minImpressions,
    minAbsDeltaClicks,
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
| **currentStart** | [**string**] |  | defaults to undefined|
| **currentEnd** | [**string**] |  | defaults to undefined|
| **priorStart** | [**string**] |  | defaults to undefined|
| **priorEnd** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **altitude** | **DecayAltitude** |  | (optional) defaults to undefined|
| **direction** | **DecayDirection** |  | (optional) defaults to undefined|
| **minImpressions** | [**number**] |  | (optional) defaults to 100|
| **minAbsDeltaClicks** | [**number**] |  | (optional) defaults to 0|
| **sortBy** | **DecaySort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedDecayResponse**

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

