# AmICitedAdsRadarApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAdsRadar**](#getadsradar) | **GET** /v2/amicited/analytics/ad-radar | Get Ads Radar|

# **getAdsRadar**
> AmICitedAdsRadarResponse getAdsRadar()

The Ads radar report: the sponsored placements AI answers carried for the domain\'s tracked prompts, as headline counts against the previous window, ads per day, and the most shown ads and advertisers.

### Example

```typescript
import {
    AmICitedAdsRadarApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAdsRadarApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to report on (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Restrict every figure to the answers of one AI engine (e.g. \'chatgpt\'). Omit for all engines. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. (optional) (default to undefined)

const { status, data } = await apiInstance.getAdsRadar(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to report on | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Restrict every figure to the answers of one AI engine (e.g. \&#39;chatgpt\&#39;). Omit for all engines. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | (optional) defaults to undefined|


### Return type

**AmICitedAdsRadarResponse**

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

