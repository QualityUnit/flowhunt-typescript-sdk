# AmICitedRankingsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getRankingsMeta**](#getrankingsmeta) | **GET** /v2/public/amicited/rankings/meta | Get Rankings Meta|
|[**getRankingsReport**](#getrankingsreport) | **GET** /v2/public/amicited/rankings/{week}/{report}/{engine}/{category}/{intent}/{period} | Get Rankings Report|

# **getRankingsMeta**
> RankingsMetaResponse getRankingsMeta()

The catalogue, the published weeks and every publication threshold.

### Example

```typescript
import {
    AmICitedRankingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedRankingsApi(configuration);

const { status, data } = await apiInstance.getRankingsMeta();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**RankingsMetaResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getRankingsReport**
> RankingsReportResponse getRankingsReport()

One report for one split and period of a published week.  ``week`` is ``latest`` or an ISO week such as ``2026-W42``; ``all`` stands for \"not split\" in the engine, category and intent segments.

### Example

```typescript
import {
    AmICitedRankingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedRankingsApi(configuration);

let week: string; // (default to undefined)
let report: string; // (default to undefined)
let engine: string; // (default to undefined)
let category: string; // (default to undefined)
let intent: string; // (default to undefined)
let period: string; // (default to undefined)

const { status, data } = await apiInstance.getRankingsReport(
    week,
    report,
    engine,
    category,
    intent,
    period
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **week** | [**string**] |  | defaults to undefined|
| **report** | [**string**] |  | defaults to undefined|
| **engine** | [**string**] |  | defaults to undefined|
| **category** | [**string**] |  | defaults to undefined|
| **intent** | [**string**] |  | defaults to undefined|
| **period** | [**string**] |  | defaults to undefined|


### Return type

**RankingsReportResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

