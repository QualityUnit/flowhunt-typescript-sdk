# AmICitedCampaignDiagnosticsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getCampaignDiagnostics**](#getcampaigndiagnostics) | **GET** /v2/amicited/campaign-diagnostics | Get Campaign Diagnostics|

# **getCampaignDiagnostics**
> AmICitedCampaignDiagnosticsResponse getCampaignDiagnostics()

Return which campaigns to scale, keep testing or stop, with the evidence.

### Example

```typescript
import {
    AmICitedCampaignDiagnosticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCampaignDiagnosticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let metric: 'shop_orders' | 'platform_conversions' | 'ga4_conversions'; //Count shop orders attributed to the campaign, GA4 last-touch conversions of tracked visits (both comparable across platforms), or the platform\'s own reported conversions. Omitted: the first of these that has acquisitions in the window (optional) (default to undefined)
let adPlatform: 'meta_ads' | 'google_ads' | 'bing_ads' | 'linkedin_ads' | 'chatgpt_ads'; //Limit the cohort to one platform. Platform conversions always use one platform; without this, the one that spent the most (optional) (default to undefined)
let targetCpaMicros: number; //Target cost per acquisition in reporting-currency micros; the cohort\'s average CPA when omitted (optional) (default to undefined)

const { status, data } = await apiInstance.getCampaignDiagnostics(
    workspaceId,
    domainId,
    startDate,
    endDate,
    metric,
    adPlatform,
    targetCpaMicros
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **metric** | [**&#39;shop_orders&#39; | &#39;platform_conversions&#39; | &#39;ga4_conversions&#39;**]**Array<&#39;shop_orders&#39; &#124; &#39;platform_conversions&#39; &#124; &#39;ga4_conversions&#39;>** | Count shop orders attributed to the campaign, GA4 last-touch conversions of tracked visits (both comparable across platforms), or the platform\&#39;s own reported conversions. Omitted: the first of these that has acquisitions in the window | (optional) defaults to undefined|
| **adPlatform** | [**&#39;meta_ads&#39; | &#39;google_ads&#39; | &#39;bing_ads&#39; | &#39;linkedin_ads&#39; | &#39;chatgpt_ads&#39;**]**Array<&#39;meta_ads&#39; &#124; &#39;google_ads&#39; &#124; &#39;bing_ads&#39; &#124; &#39;linkedin_ads&#39; &#124; &#39;chatgpt_ads&#39;>** | Limit the cohort to one platform. Platform conversions always use one platform; without this, the one that spent the most | (optional) defaults to undefined|
| **targetCpaMicros** | [**number**] | Target cost per acquisition in reporting-currency micros; the cohort\&#39;s average CPA when omitted | (optional) defaults to undefined|


### Return type

**AmICitedCampaignDiagnosticsResponse**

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

