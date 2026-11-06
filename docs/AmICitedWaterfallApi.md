# AmICitedWaterfallApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getClickWaterfall**](#getclickwaterfall) | **GET** /v2/amicited/waterfall/clicks | Get Click Waterfall|

# **getClickWaterfall**
> AmICitedClickWaterfallResponse getClickWaterfall()

Decompose the organic click change between two comparable periods.  Every query, page or directory is classified as new, improved, declined or lost, plus an explicit unattributed bucket carrying the clicks Search Console reports but will not name. The buckets sum exactly to the net change; incomparable periods are refused with a 400 rather than answered.

### Example

```typescript
import {
    AmICitedWaterfallApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedWaterfallApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let currentStart: string; // (default to undefined)
let currentEnd: string; // (default to undefined)
let priorStart: string; // (default to undefined)
let priorEnd: string; // (default to undefined)
let altitude: WaterfallAltitude; // (optional) (default to undefined)
let contributorLimit: number; // (optional) (default to 10)
let contributorOffset: number; // (optional) (default to 0)
let search: string; // (optional) (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let intent: string; // (optional) (default to undefined)
let organicOnly: boolean; //Count organic search clicks only, without paid search-term clicks (optional) (default to false)

const { status, data } = await apiInstance.getClickWaterfall(
    workspaceId,
    domainId,
    currentStart,
    currentEnd,
    priorStart,
    priorEnd,
    altitude,
    contributorLimit,
    contributorOffset,
    search,
    filter,
    intent,
    organicOnly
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
| **altitude** | **WaterfallAltitude** |  | (optional) defaults to undefined|
| **contributorLimit** | [**number**] |  | (optional) defaults to 10|
| **contributorOffset** | [**number**] |  | (optional) defaults to 0|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **intent** | [**string**] |  | (optional) defaults to undefined|
| **organicOnly** | [**boolean**] | Count organic search clicks only, without paid search-term clicks | (optional) defaults to false|


### Return type

**AmICitedClickWaterfallResponse**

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

