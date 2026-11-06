# AmICitedChatGPTAdsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**archiveChatgptAdsCustomAudience**](#archivechatgptadscustomaudience) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/archive | Archive Chatgpt Ads Custom Audience|
|[**changeChatgptAdsCustomAudienceMembers**](#changechatgptadscustomaudiencemembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/members | Change Chatgpt Ads Custom Audience Members|
|[**createChatgptAd**](#createchatgptad) | **POST** /v2/amicited/chatgpt-platform/creatives | Create Chatgpt Ad|
|[**createChatgptAdGroup**](#createchatgptadgroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups | Create Chatgpt Ad Group|
|[**createChatgptAdsCampaign**](#createchatgptadscampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns | Create Chatgpt Ads Campaign|
|[**createChatgptAdsConversionsApiKey**](#createchatgptadsconversionsapikey) | **POST** /v2/amicited/chatgpt-platform/conversions/api-keys | Create Chatgpt Ads Conversions Api Key|
|[**createChatgptAdsCustomAudience**](#createchatgptadscustomaudience) | **POST** /v2/amicited/chatgpt-platform/audiences | Create Chatgpt Ads Custom Audience|
|[**createChatgptAdsEventSetting**](#createchatgptadseventsetting) | **POST** /v2/amicited/chatgpt-platform/conversions/event-settings | Create Chatgpt Ads Event Setting|
|[**createChatgptAdsPixel**](#createchatgptadspixel) | **POST** /v2/amicited/chatgpt-platform/conversions/pixels | Create Chatgpt Ads Pixel|
|[**getAdsSemanticMap**](#getadssemanticmap) | **GET** /v2/amicited/chatgpt-platform/semantic-map | Get Ads Semantic Map|
|[**getAdsSemanticMapStatus**](#getadssemanticmapstatus) | **GET** /v2/amicited/chatgpt-platform/semantic-map/status | Get Ads Semantic Map Status|
|[**getChatgptAdsBulkJob**](#getchatgptadsbulkjob) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id} | Get Chatgpt Ads Bulk Job|
|[**getChatgptAdsConnection**](#getchatgptadsconnection) | **GET** /v2/amicited/chatgpt-platform/connection | Get Chatgpt Ads Connection|
|[**getChatgptAdsCustomAudience**](#getchatgptadscustomaudience) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id} | Get Chatgpt Ads Custom Audience|
|[**getChatgptAdsCustomAudienceOperation**](#getchatgptadscustomaudienceoperation) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id}/operations/{operation_id} | Get Chatgpt Ads Custom Audience Operation|
|[**getChatgptAdsEntity**](#getchatgptadsentity) | **GET** /v2/amicited/chatgpt-platform/{resource}/{resource_id} | Get Chatgpt Ads Entity|
|[**listChatgptAdGroups**](#listchatgptadgroups) | **GET** /v2/amicited/chatgpt-platform/ad-groups | List Chatgpt Ad Groups|
|[**listChatgptAds**](#listchatgptads) | **GET** /v2/amicited/chatgpt-platform/creatives | List Chatgpt Ads|
|[**listChatgptAdsBulkJobOperations**](#listchatgptadsbulkjoboperations) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id}/operations | List Chatgpt Ads Bulk Job Operations|
|[**listChatgptAdsCampaigns**](#listchatgptadscampaigns) | **GET** /v2/amicited/chatgpt-platform/campaigns | List Chatgpt Ads Campaigns|
|[**listChatgptAdsCustomAudiences**](#listchatgptadscustomaudiences) | **GET** /v2/amicited/chatgpt-platform/audiences | List Chatgpt Ads Custom Audiences|
|[**listChatgptAdsEventSettings**](#listchatgptadseventsettings) | **GET** /v2/amicited/chatgpt-platform/conversions/event-settings | List Chatgpt Ads Event Settings|
|[**listChatgptAdsRecentPixelEvents**](#listchatgptadsrecentpixelevents) | **GET** /v2/amicited/chatgpt-platform/conversions/events | List Chatgpt Ads Recent Pixel Events|
|[**mergeChatgptAdsCustomAudiences**](#mergechatgptadscustomaudiences) | **POST** /v2/amicited/chatgpt-platform/audiences/merge | Merge Chatgpt Ads Custom Audiences|
|[**previewChatgptAd**](#previewchatgptad) | **POST** /v2/amicited/chatgpt-platform/ads/{ad_id}/preview | Preview Chatgpt Ad|
|[**queryChatgptAdsConversionInsights**](#querychatgptadsconversioninsights) | **POST** /v2/amicited/chatgpt-platform/insights/conversions | Query Chatgpt Ads Conversion Insights|
|[**queryChatgptAdsInsights**](#querychatgptadsinsights) | **POST** /v2/amicited/chatgpt-platform/insights | Query Chatgpt Ads Insights|
|[**regenerateAdsSemanticMap**](#regenerateadssemanticmap) | **POST** /v2/amicited/chatgpt-platform/semantic-map/regenerate | Regenerate Ads Semantic Map|
|[**replaceChatgptAdsCustomAudienceMembers**](#replacechatgptadscustomaudiencemembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/replace | Replace Chatgpt Ads Custom Audience Members|
|[**searchChatgptAdsLocations**](#searchchatgptadslocations) | **GET** /v2/amicited/chatgpt-platform/locations | Search Chatgpt Ads Locations|
|[**sendChatgptAdsConversionEvents**](#sendchatgptadsconversionevents) | **POST** /v2/amicited/chatgpt-platform/conversions/events | Send Chatgpt Ads Conversion Events|
|[**setChatgptAdsEntityStatus**](#setchatgptadsentitystatus) | **POST** /v2/amicited/chatgpt-platform/{resource}/{resource_id}/status | Set Chatgpt Ads Entity Status|
|[**submitChatgptAdsBulkJob**](#submitchatgptadsbulkjob) | **POST** /v2/amicited/chatgpt-platform/bulk-jobs | Submit Chatgpt Ads Bulk Job|
|[**suggestChatgptAdGroupHints**](#suggestchatgptadgrouphints) | **GET** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/hint-suggestions | Suggest Chatgpt Ad Group Hints|
|[**updateChatgptAd**](#updatechatgptad) | **POST** /v2/amicited/chatgpt-platform/creatives/{ad_id} | Update Chatgpt Ad|
|[**updateChatgptAdGroup**](#updatechatgptadgroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id} | Update Chatgpt Ad Group|
|[**updateChatgptAdGroupContextHints**](#updatechatgptadgroupcontexthints) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/context-hints | Update Chatgpt Ad Group Context Hints|
|[**updateChatgptAdsCampaign**](#updatechatgptadscampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns/{campaign_id} | Update Chatgpt Ads Campaign|
|[**updateChatgptAdsFeedProducts**](#updatechatgptadsfeedproducts) | **PATCH** /v2/amicited/chatgpt-platform/feeds/{feed_id}/products | Update Chatgpt Ads Feed Products|
|[**uploadChatgptAdsCreative**](#uploadchatgptadscreative) | **POST** /v2/amicited/chatgpt-platform/uploads | Upload Chatgpt Ads Creative|
|[**uploadChatgptAdsCustomAudienceFile**](#uploadchatgptadscustomaudiencefile) | **POST** /v2/amicited/chatgpt-platform/audiences/upload | Upload Chatgpt Ads Custom Audience File|

# **archiveChatgptAdsCustomAudience**
> ChatGPTAdsCustomAudienceResponse archiveChatgptAdsCustomAudience()

Archive a custom audience.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let audienceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.archiveChatgptAdsCustomAudience(
    audienceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **audienceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceResponse**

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

# **changeChatgptAdsCustomAudienceMembers**
> ChatGPTAdsCustomAudienceOperationResponse changeChatgptAdsCustomAudienceMembers(chatGPTAdsCustomAudienceMembersRequest)

Add or remove file-backed or inline audience members.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsCustomAudienceMembersRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let audienceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsCustomAudienceMembersRequest: ChatGPTAdsCustomAudienceMembersRequest; //

const { status, data } = await apiInstance.changeChatgptAdsCustomAudienceMembers(
    audienceId,
    workspaceId,
    chatGPTAdsCustomAudienceMembersRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsCustomAudienceMembersRequest** | **ChatGPTAdsCustomAudienceMembersRequest**|  | |
| **audienceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceOperationResponse**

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

# **createChatgptAd**
> { [key: string]: any; } createChatgptAd(chatGPTAdsAdCreateRequest)

Create an ad. The image is uploaded server-side, then the ad enters review.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsAdCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsAdCreateRequest: ChatGPTAdsAdCreateRequest; //

const { status, data } = await apiInstance.createChatgptAd(
    workspaceId,
    chatGPTAdsAdCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsAdCreateRequest** | **ChatGPTAdsAdCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **createChatgptAdGroup**
> { [key: string]: any; } createChatgptAdGroup(chatGPTAdsAdGroupCreateRequest)

Create an ad group in a campaign, with its bid and optional hints.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsAdGroupCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsAdGroupCreateRequest: ChatGPTAdsAdGroupCreateRequest; //

const { status, data } = await apiInstance.createChatgptAdGroup(
    workspaceId,
    chatGPTAdsAdGroupCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsAdGroupCreateRequest** | **ChatGPTAdsAdGroupCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **createChatgptAdsCampaign**
> { [key: string]: any; } createChatgptAdsCampaign(chatGPTAdsCampaignCreateRequest)

Create a campaign. It is created paused and spends nothing until started.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsCampaignCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsCampaignCreateRequest: ChatGPTAdsCampaignCreateRequest; //

const { status, data } = await apiInstance.createChatgptAdsCampaign(
    workspaceId,
    chatGPTAdsCampaignCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsCampaignCreateRequest** | **ChatGPTAdsCampaignCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **createChatgptAdsConversionsApiKey**
> { [key: string]: any; } createChatgptAdsConversionsApiKey(chatGPTAdsApiKeyCreateRequest)

Mint a Conversions API key. The secret is returned once and never again.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsApiKeyCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsApiKeyCreateRequest: ChatGPTAdsApiKeyCreateRequest; //

const { status, data } = await apiInstance.createChatgptAdsConversionsApiKey(
    workspaceId,
    chatGPTAdsApiKeyCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsApiKeyCreateRequest** | **ChatGPTAdsApiKeyCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **createChatgptAdsCustomAudience**
> ChatGPTAdsCustomAudienceResponse createChatgptAdsCustomAudience(chatGPTAdsCustomAudienceCreateRequest)

Create an empty or uploaded-file-backed custom audience.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsCustomAudienceCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsCustomAudienceCreateRequest: ChatGPTAdsCustomAudienceCreateRequest; //

const { status, data } = await apiInstance.createChatgptAdsCustomAudience(
    workspaceId,
    chatGPTAdsCustomAudienceCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsCustomAudienceCreateRequest** | **ChatGPTAdsCustomAudienceCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceResponse**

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

# **createChatgptAdsEventSetting**
> { [key: string]: any; } createChatgptAdsEventSetting(chatGPTAdsEventSettingCreateRequest)

Define a conversion event, which conversion bidding requires.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsEventSettingCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsEventSettingCreateRequest: ChatGPTAdsEventSettingCreateRequest; //

const { status, data } = await apiInstance.createChatgptAdsEventSetting(
    workspaceId,
    chatGPTAdsEventSettingCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsEventSettingCreateRequest** | **ChatGPTAdsEventSettingCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **createChatgptAdsPixel**
> { [key: string]: any; } createChatgptAdsPixel(chatGPTAdsPixelCreateRequest)

Create a web pixel.  The response carries the only copy of its ids: the API has no endpoint to read a pixel back, so the caller must show them.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsPixelCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsPixelCreateRequest: ChatGPTAdsPixelCreateRequest; //

const { status, data } = await apiInstance.createChatgptAdsPixel(
    workspaceId,
    chatGPTAdsPixelCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsPixelCreateRequest** | **ChatGPTAdsPixelCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **getAdsSemanticMap**
> AdsSemanticMapResponse getAdsSemanticMap()

Return the ad account\'s semantic map: hints, targeted pages, fan-out queries.  One document for the whole account. Each point carries its campaign and ad group, so the dashboard, a campaign and an ad group all render from this single projection — narrowing the view filters points rather than moving them.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain whose prompts to plot (default to undefined)

const { status, data } = await apiInstance.getAdsSemanticMap(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain whose prompts to plot | defaults to undefined|


### Return type

**AdsSemanticMapResponse**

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

# **getAdsSemanticMapStatus**
> SemanticMapStatusResponse getAdsSemanticMapStatus()

Return only the map\'s generation status (a cheap poll while it builds).

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain whose prompts to plot (default to undefined)

const { status, data } = await apiInstance.getAdsSemanticMapStatus(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain whose prompts to plot | defaults to undefined|


### Return type

**SemanticMapStatusResponse**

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

# **getChatgptAdsBulkJob**
> { [key: string]: any; } getChatgptAdsBulkJob()

Read a bulk job\'s status, for polling it to a terminal state.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let jobId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getChatgptAdsBulkJob(
    jobId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **jobId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**{ [key: string]: any; }**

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

# **getChatgptAdsConnection**
> ChatGPTAdsConnectionResponse getChatgptAdsConnection()

Report whether ChatGPT Ads is connected, and which ad account.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getChatgptAdsConnection(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsConnectionResponse**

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

# **getChatgptAdsCustomAudience**
> ChatGPTAdsCustomAudienceResponse getChatgptAdsCustomAudience()

Read one custom audience.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let audienceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getChatgptAdsCustomAudience(
    audienceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **audienceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceResponse**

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

# **getChatgptAdsCustomAudienceOperation**
> ChatGPTAdsCustomAudienceOperationResponse getChatgptAdsCustomAudienceOperation()

Poll an audience membership operation.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let audienceId: string; // (default to undefined)
let operationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getChatgptAdsCustomAudienceOperation(
    audienceId,
    operationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **audienceId** | [**string**] |  | defaults to undefined|
| **operationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceOperationResponse**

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

# **getChatgptAdsEntity**
> { [key: string]: any; } getChatgptAdsEntity()

Read one campaign, ad group, or ad for its detail view.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let resource: string; // (default to undefined)
let resourceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getChatgptAdsEntity(
    resource,
    resourceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **resource** | [**string**] |  | defaults to undefined|
| **resourceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**{ [key: string]: any; }**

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

# **listChatgptAdGroups**
> ChatGPTAdsEntitiesResponse listChatgptAdGroups()

List a campaign\'s ad groups. The API requires the parent campaign id.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let campaignId: string; //Campaign whose ad groups to list (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; //Rows per page (optional) (default to undefined)
let after: string; //Cursor from a previous last_id (optional) (default to undefined)
let before: string; //Cursor from a previous first_id (optional) (default to undefined)

const { status, data } = await apiInstance.listChatgptAdGroups(
    campaignId,
    workspaceId,
    limit,
    after,
    before
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **campaignId** | [**string**] | Campaign whose ad groups to list | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] | Rows per page | (optional) defaults to undefined|
| **after** | [**string**] | Cursor from a previous last_id | (optional) defaults to undefined|
| **before** | [**string**] | Cursor from a previous first_id | (optional) defaults to undefined|


### Return type

**ChatGPTAdsEntitiesResponse**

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

# **listChatgptAds**
> ChatGPTAdsEntitiesResponse listChatgptAds()

List an ad group\'s ads. The API requires the parent ad group id.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let adGroupId: string; //Ad group whose ads to list (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; //Rows per page (optional) (default to undefined)
let after: string; //Cursor from a previous last_id (optional) (default to undefined)
let before: string; //Cursor from a previous first_id (optional) (default to undefined)

const { status, data } = await apiInstance.listChatgptAds(
    adGroupId,
    workspaceId,
    limit,
    after,
    before
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **adGroupId** | [**string**] | Ad group whose ads to list | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] | Rows per page | (optional) defaults to undefined|
| **after** | [**string**] | Cursor from a previous last_id | (optional) defaults to undefined|
| **before** | [**string**] | Cursor from a previous first_id | (optional) defaults to undefined|


### Return type

**ChatGPTAdsEntitiesResponse**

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

# **listChatgptAdsBulkJobOperations**
> { [key: string]: any; } listChatgptAdsBulkJobOperations()

Per-operation results: what each one did, or why it did not.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let jobId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; //Rows per page (optional) (default to undefined)
let after: string; //Cursor from a previous last_id (optional) (default to undefined)
let before: string; //Cursor from a previous first_id (optional) (default to undefined)

const { status, data } = await apiInstance.listChatgptAdsBulkJobOperations(
    jobId,
    workspaceId,
    limit,
    after,
    before
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **jobId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] | Rows per page | (optional) defaults to undefined|
| **after** | [**string**] | Cursor from a previous last_id | (optional) defaults to undefined|
| **before** | [**string**] | Cursor from a previous first_id | (optional) defaults to undefined|


### Return type

**{ [key: string]: any; }**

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

# **listChatgptAdsCampaigns**
> ChatGPTAdsCampaignsResponse listChatgptAdsCampaigns()

List campaigns, for the insights scope selector.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; //Rows per page (optional) (default to undefined)
let after: string; //Cursor from a previous last_id (optional) (default to undefined)
let before: string; //Cursor from a previous first_id (optional) (default to undefined)

const { status, data } = await apiInstance.listChatgptAdsCampaigns(
    workspaceId,
    limit,
    after,
    before
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] | Rows per page | (optional) defaults to undefined|
| **after** | [**string**] | Cursor from a previous last_id | (optional) defaults to undefined|
| **before** | [**string**] | Cursor from a previous first_id | (optional) defaults to undefined|


### Return type

**ChatGPTAdsCampaignsResponse**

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

# **listChatgptAdsCustomAudiences**
> ChatGPTAdsCustomAudiencesResponse listChatgptAdsCustomAudiences()

List custom audiences, preserving repeated audience-id query parameters.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to undefined)
let after: string; // (optional) (default to undefined)
let before: string; // (optional) (default to undefined)
let intendedUse: string; // (optional) (default to undefined)
let customAudienceIds: Array<string>; // (optional) (default to undefined)
let matchedCountGranularity: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.listChatgptAdsCustomAudiences(
    workspaceId,
    limit,
    after,
    before,
    intendedUse,
    customAudienceIds,
    matchedCountGranularity
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to undefined|
| **after** | [**string**] |  | (optional) defaults to undefined|
| **before** | [**string**] |  | (optional) defaults to undefined|
| **intendedUse** | [**string**] |  | (optional) defaults to undefined|
| **customAudienceIds** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **matchedCountGranularity** | [**string**] |  | (optional) defaults to undefined|


### Return type

**ChatGPTAdsCustomAudiencesResponse**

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

# **listChatgptAdsEventSettings**
> { [key: string]: any; } listChatgptAdsEventSettings()

List conversion event definitions, their sources and what references them.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; //Rows per page (optional) (default to undefined)
let after: string; //Cursor from a previous last_id (optional) (default to undefined)
let before: string; //Cursor from a previous first_id (optional) (default to undefined)

const { status, data } = await apiInstance.listChatgptAdsEventSettings(
    workspaceId,
    limit,
    after,
    before
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] | Rows per page | (optional) defaults to undefined|
| **after** | [**string**] | Cursor from a previous last_id | (optional) defaults to undefined|
| **before** | [**string**] | Cursor from a previous first_id | (optional) defaults to undefined|


### Return type

**{ [key: string]: any; }**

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

# **listChatgptAdsRecentPixelEvents**
> { [key: string]: any; } listChatgptAdsRecentPixelEvents()

Read recent events received for a pixel.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let pixelId: string; //Pixel whose recent events to inspect (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listChatgptAdsRecentPixelEvents(
    pixelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pixelId** | [**string**] | Pixel whose recent events to inspect | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**{ [key: string]: any; }**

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

# **mergeChatgptAdsCustomAudiences**
> ChatGPTAdsCustomAudienceResponse mergeChatgptAdsCustomAudiences(chatGPTAdsCustomAudienceMergeRequest)

Merge ready audiences into a new custom audience.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsCustomAudienceMergeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsCustomAudienceMergeRequest: ChatGPTAdsCustomAudienceMergeRequest; //

const { status, data } = await apiInstance.mergeChatgptAdsCustomAudiences(
    workspaceId,
    chatGPTAdsCustomAudienceMergeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsCustomAudienceMergeRequest** | **ChatGPTAdsCustomAudienceMergeRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceResponse**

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

# **previewChatgptAd**
> ChatGPTAdsAdPreviewResponse previewChatgptAd()

Create a 24-hour preview link without changing ad delivery.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let adId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.previewChatgptAd(
    adId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **adId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsAdPreviewResponse**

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

# **queryChatgptAdsConversionInsights**
> ChatGPTAdsConversionInsightsResponse queryChatgptAdsConversionInsights(chatGPTAdsConversionInsightsRequest)

Read conversion-attribution insights.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsConversionInsightsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsConversionInsightsRequest: ChatGPTAdsConversionInsightsRequest; //

const { status, data } = await apiInstance.queryChatgptAdsConversionInsights(
    workspaceId,
    chatGPTAdsConversionInsightsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsConversionInsightsRequest** | **ChatGPTAdsConversionInsightsRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsConversionInsightsResponse**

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

# **queryChatgptAdsInsights**
> ChatGPTAdsInsightsResponse queryChatgptAdsInsights(chatGPTAdsInsightsRequest)

Run an insights query.  POST rather than GET: the query carries repeated structured objects (time_ranges, filters, sort) that are unwieldy and easy to mis-encode as query strings.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsInsightsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsInsightsRequest: ChatGPTAdsInsightsRequest; //

const { status, data } = await apiInstance.queryChatgptAdsInsights(
    workspaceId,
    chatGPTAdsInsightsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsInsightsRequest** | **ChatGPTAdsInsightsRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsInsightsResponse**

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

# **regenerateAdsSemanticMap**
> SemanticMapRegenerateResponse regenerateAdsSemanticMap()

Queue a rebuild of the ad account\'s semantic map (Celery, singleton).

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain whose prompts to plot (default to undefined)
let adGroupId: string; //Also vectorize this ad group\'s landing pages. Only its own screen plots page content, and a page costs ~300 embeddings, so this is opt-in. (optional) (default to undefined)

const { status, data } = await apiInstance.regenerateAdsSemanticMap(
    workspaceId,
    domainId,
    adGroupId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain whose prompts to plot | defaults to undefined|
| **adGroupId** | [**string**] | Also vectorize this ad group\&#39;s landing pages. Only its own screen plots page content, and a page costs ~300 embeddings, so this is opt-in. | (optional) defaults to undefined|


### Return type

**SemanticMapRegenerateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **replaceChatgptAdsCustomAudienceMembers**
> ChatGPTAdsCustomAudienceOperationResponse replaceChatgptAdsCustomAudienceMembers(chatGPTAdsCustomAudienceReplaceRequest)

Replace every audience member from an uploaded identifier file.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsCustomAudienceReplaceRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let audienceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsCustomAudienceReplaceRequest: ChatGPTAdsCustomAudienceReplaceRequest; //

const { status, data } = await apiInstance.replaceChatgptAdsCustomAudienceMembers(
    audienceId,
    workspaceId,
    chatGPTAdsCustomAudienceReplaceRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsCustomAudienceReplaceRequest** | **ChatGPTAdsCustomAudienceReplaceRequest**|  | |
| **audienceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceOperationResponse**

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

# **searchChatgptAdsLocations**
> { [key: string]: any; } searchChatgptAdsLocations()

Search targetable locations for the campaign targeting picker.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let query: string; //Location name to search (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.searchChatgptAdsLocations(
    query,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **query** | [**string**] | Location name to search | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**{ [key: string]: any; }**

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

# **sendChatgptAdsConversionEvents**
> { [key: string]: any; } sendChatgptAdsConversionEvents(chatGPTAdsConversionEventsRequest)

Send conversion events using the request\'s one-off Conversions API key.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsConversionEventsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsConversionEventsRequest: ChatGPTAdsConversionEventsRequest; //

const { status, data } = await apiInstance.sendChatgptAdsConversionEvents(
    workspaceId,
    chatGPTAdsConversionEventsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsConversionEventsRequest** | **ChatGPTAdsConversionEventsRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **setChatgptAdsEntityStatus**
> { [key: string]: any; } setChatgptAdsEntityStatus(chatGPTAdsStatusRequest)

Activate, pause or archive one campaign, ad group or ad.  Declared before the entity read below so the two-segment GET route cannot swallow this path.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsStatusRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let resource: string; // (default to undefined)
let resourceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsStatusRequest: ChatGPTAdsStatusRequest; //

const { status, data } = await apiInstance.setChatgptAdsEntityStatus(
    resource,
    resourceId,
    workspaceId,
    chatGPTAdsStatusRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsStatusRequest** | **ChatGPTAdsStatusRequest**|  | |
| **resource** | [**string**] |  | defaults to undefined|
| **resourceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **submitChatgptAdsBulkJob**
> { [key: string]: any; } submitChatgptAdsBulkJob(chatGPTAdsBulkJobRequest)

Submit a bulk mutation job, or dry-run it.  Dry run by default: a job that changes live advertising state has to ask.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsBulkJobRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsBulkJobRequest: ChatGPTAdsBulkJobRequest; //

const { status, data } = await apiInstance.submitChatgptAdsBulkJob(
    workspaceId,
    chatGPTAdsBulkJobRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsBulkJobRequest** | **ChatGPTAdsBulkJobRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **suggestChatgptAdGroupHints**
> ChatGPTAdsHintSuggestionsResponse suggestChatgptAdGroupHints()

Fan-out queries from the domain\'s tracked prompts, minus existing hints.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let adGroupId: string; // (default to undefined)
let domainId: string; //AmICited domain whose prompts to use (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.suggestChatgptAdGroupHints(
    adGroupId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **adGroupId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain whose prompts to use | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsHintSuggestionsResponse**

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

# **updateChatgptAd**
> { [key: string]: any; } updateChatgptAd(chatGPTAdsAdUpdateRequest)

Change an ad\'s name, or replace its creative.  A creative edit needs title, body and target URL together, keeps the current image unless a new `image_url` is supplied, and returns the ad to review — so it stops serving until it is approved again.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsAdUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let adId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsAdUpdateRequest: ChatGPTAdsAdUpdateRequest; //

const { status, data } = await apiInstance.updateChatgptAd(
    adId,
    workspaceId,
    chatGPTAdsAdUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsAdUpdateRequest** | **ChatGPTAdsAdUpdateRequest**|  | |
| **adId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **updateChatgptAdGroup**
> { [key: string]: any; } updateChatgptAdGroup(chatGPTAdsAdGroupUpdateRequest)

Change an ad group\'s name, description, bid or context hints.  The bid needs both `billing_event_type` and `max_bid_micros`; the API rejects either on its own. An ad group cannot be moved to another campaign.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsAdGroupUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let adGroupId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsAdGroupUpdateRequest: ChatGPTAdsAdGroupUpdateRequest; //

const { status, data } = await apiInstance.updateChatgptAdGroup(
    adGroupId,
    workspaceId,
    chatGPTAdsAdGroupUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsAdGroupUpdateRequest** | **ChatGPTAdsAdGroupUpdateRequest**|  | |
| **adGroupId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **updateChatgptAdGroupContextHints**
> ChatGPTAdsEntitiesResponse updateChatgptAdGroupContextHints(chatGPTAdsContextHintsRequest)

Replace an ad group\'s context hints.  Changes targeting on live ads. The API replaces the whole array, so the body is the complete desired list — adding, editing and removing are one call.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsContextHintsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let adGroupId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsContextHintsRequest: ChatGPTAdsContextHintsRequest; //

const { status, data } = await apiInstance.updateChatgptAdGroupContextHints(
    adGroupId,
    workspaceId,
    chatGPTAdsContextHintsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsContextHintsRequest** | **ChatGPTAdsContextHintsRequest**|  | |
| **adGroupId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ChatGPTAdsEntitiesResponse**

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

# **updateChatgptAdsCampaign**
> { [key: string]: any; } updateChatgptAdsCampaign(chatGPTAdsCampaignUpdateRequest)

Change a campaign\'s name, description, budget, schedule or targeting.  Only the fields present in the body are touched. Bidding type and product-feed mode are fixed at creation — the API rejects both on update.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsCampaignUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let campaignId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsCampaignUpdateRequest: ChatGPTAdsCampaignUpdateRequest; //

const { status, data } = await apiInstance.updateChatgptAdsCampaign(
    campaignId,
    workspaceId,
    chatGPTAdsCampaignUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsCampaignUpdateRequest** | **ChatGPTAdsCampaignUpdateRequest**|  | |
| **campaignId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **updateChatgptAdsFeedProducts**
> { [key: string]: any; } updateChatgptAdsFeedProducts(chatGPTAdsFeedProductsUpdateRequest)

Update product fields in an account feed.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration,
    ChatGPTAdsFeedProductsUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let feedId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let chatGPTAdsFeedProductsUpdateRequest: ChatGPTAdsFeedProductsUpdateRequest; //

const { status, data } = await apiInstance.updateChatgptAdsFeedProducts(
    feedId,
    workspaceId,
    chatGPTAdsFeedProductsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chatGPTAdsFeedProductsUpdateRequest** | **ChatGPTAdsFeedProductsUpdateRequest**|  | |
| **feedId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **uploadChatgptAdsCreative**
> { [key: string]: any; } uploadChatgptAdsCreative()

Upload a creative image from the browser and return its `file_id`.  The multipart counterpart to passing an `image_url`: the file goes to the API from here, because the key that signs the upload never reaches the browser. The returned `file_id` is what an ad create or edit then references.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let file: string; //Creative image: PNG, JPEG or WEBP (default to undefined)

const { status, data } = await apiInstance.uploadChatgptAdsCreative(
    workspaceId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **file** | [**string**] | Creative image: PNG, JPEG or WEBP | defaults to undefined|


### Return type

**{ [key: string]: any; }**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **uploadChatgptAdsCustomAudienceFile**
> ChatGPTAdsCustomAudienceUploadResponse uploadChatgptAdsCustomAudienceFile()

Upload audience identifiers and return the metadata needed by create.

### Example

```typescript
import {
    AmICitedChatGPTAdsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedChatGPTAdsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let file: string; //Audience identifier file (default to undefined)

const { status, data } = await apiInstance.uploadChatgptAdsCustomAudienceFile(
    workspaceId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **file** | [**string**] | Audience identifier file | defaults to undefined|


### Return type

**ChatGPTAdsCustomAudienceUploadResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

