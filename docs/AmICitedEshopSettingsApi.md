# AmICitedEshopSettingsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**clearMarketingChannelDays**](#clearmarketingchanneldays) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | Clear Marketing Channel Days|
|[**deleteEshopCostInputs**](#deleteeshopcostinputs) | **DELETE** /v2/amicited/eshop-settings/cost-inputs/{effective_from} | Delete Eshop Cost Inputs|
|[**deleteEshopCustomCost**](#deleteeshopcustomcost) | **DELETE** /v2/amicited/eshop-settings/custom-costs/{cost_id} | Delete Eshop Custom Cost|
|[**deleteEshopProductCost**](#deleteeshopproductcost) | **DELETE** /v2/amicited/eshop-settings/product-costs/{effective_from} | Delete Eshop Product Cost|
|[**deleteEshopProfitPlan**](#deleteeshopprofitplan) | **DELETE** /v2/amicited/eshop-settings/profit-plans/{period_start} | Delete Eshop Profit Plan|
|[**deleteMarketingChannel**](#deletemarketingchannel) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id} | Delete Marketing Channel|
|[**exportEshopCustomCosts**](#exporteshopcustomcosts) | **GET** /v2/amicited/eshop-settings/custom-costs/export | Export Eshop Custom Costs|
|[**exportEshopProductCosts**](#exporteshopproductcosts) | **GET** /v2/amicited/eshop-settings/product-costs/export | Export Eshop Product Costs|
|[**exportMarketingChannelDays**](#exportmarketingchanneldays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/export | Export Marketing Channel Days|
|[**getCurrentEshopProfitPlan**](#getcurrenteshopprofitplan) | **GET** /v2/amicited/eshop-settings/profit-plans/current | Get Current Eshop Profit Plan|
|[**getEshopSettings**](#geteshopsettings) | **GET** /v2/amicited/eshop-settings | Get Eshop Settings|
|[**importEshopCustomCosts**](#importeshopcustomcosts) | **POST** /v2/amicited/eshop-settings/custom-costs/import | Import Eshop Custom Costs|
|[**importEshopProductCosts**](#importeshopproductcosts) | **POST** /v2/amicited/eshop-settings/product-costs/import | Import Eshop Product Costs|
|[**importMarketingChannelDays**](#importmarketingchanneldays) | **POST** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/import | Import Marketing Channel Days|
|[**importMarketingChannels**](#importmarketingchannels) | **POST** /v2/amicited/eshop-settings/marketing-channels/import | Import Marketing Channels|
|[**listEshopCostInputs**](#listeshopcostinputs) | **GET** /v2/amicited/eshop-settings/cost-inputs | List Eshop Cost Inputs|
|[**listEshopCostsInForce**](#listeshopcostsinforce) | **GET** /v2/amicited/eshop-settings/product-costs/current | List Eshop Costs In Force|
|[**listEshopCostsOverlapping**](#listeshopcostsoverlapping) | **GET** /v2/amicited/eshop-settings/product-costs/history | List Eshop Costs Overlapping|
|[**listEshopCurrencies**](#listeshopcurrencies) | **GET** /v2/amicited/eshop-settings/currencies | List Eshop Currencies|
|[**listEshopCustomCosts**](#listeshopcustomcosts) | **GET** /v2/amicited/eshop-settings/custom-costs | List Eshop Custom Costs|
|[**listEshopPaymentMap**](#listeshoppaymentmap) | **GET** /v2/amicited/eshop-settings/payment-map | List Eshop Payment Map|
|[**listEshopProductCosts**](#listeshopproductcosts) | **GET** /v2/amicited/eshop-settings/product-costs | List Eshop Product Costs|
|[**listEshopProfitPlans**](#listeshopprofitplans) | **GET** /v2/amicited/eshop-settings/profit-plans | List Eshop Profit Plans|
|[**listEshopStatusMap**](#listeshopstatusmap) | **GET** /v2/amicited/eshop-settings/status-map | List Eshop Status Map|
|[**listMarketingChannelDays**](#listmarketingchanneldays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | List Marketing Channel Days|
|[**listMarketingChannels**](#listmarketingchannels) | **GET** /v2/amicited/eshop-settings/marketing-channels | List Marketing Channels|
|[**setEshopCustomerIdentity**](#seteshopcustomeridentity) | **PUT** /v2/amicited/eshop-settings/customer-identity | Set Eshop Customer Identity|
|[**setEshopProductCost**](#seteshopproductcost) | **PUT** /v2/amicited/eshop-settings/product-costs/current | Set Eshop Product Cost|
|[**setEshopProductCosts**](#seteshopproductcosts) | **PUT** /v2/amicited/eshop-settings/product-costs/current/batch | Set Eshop Product Costs|
|[**updateEshopSettings**](#updateeshopsettings) | **PUT** /v2/amicited/eshop-settings | Update Eshop Settings|
|[**upsertEshopCostInputs**](#upserteshopcostinputs) | **PUT** /v2/amicited/eshop-settings/cost-inputs | Upsert Eshop Cost Inputs|
|[**upsertEshopCustomCost**](#upserteshopcustomcost) | **PUT** /v2/amicited/eshop-settings/custom-costs | Upsert Eshop Custom Cost|
|[**upsertEshopPaymentMap**](#upserteshoppaymentmap) | **PUT** /v2/amicited/eshop-settings/payment-map | Upsert Eshop Payment Map|
|[**upsertEshopProductCost**](#upserteshopproductcost) | **PUT** /v2/amicited/eshop-settings/product-costs | Upsert Eshop Product Cost|
|[**upsertEshopProfitPlan**](#upserteshopprofitplan) | **PUT** /v2/amicited/eshop-settings/profit-plans | Upsert Eshop Profit Plan|
|[**upsertEshopStatusMap**](#upserteshopstatusmap) | **PUT** /v2/amicited/eshop-settings/status-map | Upsert Eshop Status Map|
|[**upsertMarketingChannel**](#upsertmarketingchannel) | **PUT** /v2/amicited/eshop-settings/marketing-channels | Upsert Marketing Channel|

# **clearMarketingChannelDays**
> clearMarketingChannelDays()

Remove every imported daily row of one channel.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let channelId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.clearMarketingChannelDays(
    channelId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **channelId** | [**string**] |  | defaults to undefined|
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

# **deleteEshopCostInputs**
> deleteEshopCostInputs()

Delete one cost-input period.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let effectiveFrom: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.deleteEshopCostInputs(
    effectiveFrom,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **effectiveFrom** | [**string**] |  | defaults to undefined|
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

# **deleteEshopCustomCost**
> deleteEshopCustomCost()

Delete one custom cost.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let costId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.deleteEshopCustomCost(
    costId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **costId** | [**string**] |  | defaults to undefined|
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

# **deleteEshopProductCost**
> deleteEshopProductCost()

Delete one product\'s cost period.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let effectiveFrom: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let productKey: string; // (default to undefined)

const { status, data } = await apiInstance.deleteEshopProductCost(
    effectiveFrom,
    workspaceId,
    domainId,
    productKey
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **effectiveFrom** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **productKey** | [**string**] |  | defaults to undefined|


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

# **deleteEshopProfitPlan**
> deleteEshopProfitPlan()

Delete one profit-plan period.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let periodStart: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.deleteEshopProfitPlan(
    periodStart,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **periodStart** | [**string**] |  | defaults to undefined|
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

# **deleteMarketingChannel**
> deleteMarketingChannel()

Delete a channel and its daily rows; its costs stay, unassigned.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let channelId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.deleteMarketingChannel(
    channelId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **channelId** | [**string**] |  | defaults to undefined|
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

# **exportEshopCustomCosts**
> any exportEshopCustomCosts()

Download the domain\'s whole custom cost table as CSV.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.exportEshopCustomCosts(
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

**any**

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

# **exportEshopProductCosts**
> any exportEshopProductCosts()

Download the domain\'s complete cost table as CSV.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.exportEshopProductCosts(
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

**any**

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

# **exportMarketingChannelDays**
> any exportMarketingChannelDays()

Download a channel\'s daily rows as the CSV the import accepts.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let channelId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.exportMarketingChannelDays(
    channelId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **channelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**any**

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

# **getCurrentEshopProfitPlan**
> AmICitedEshopProfitPlanResponse getCurrentEshopProfitPlan()

Return the profit plan covering today, or null when none does.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getCurrentEshopProfitPlan(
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

**AmICitedEshopProfitPlanResponse**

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

# **getEshopSettings**
> AmICitedEshopSettingsResponse getEshopSettings()

Return a domain\'s reporting currency and exchange rates.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getEshopSettings(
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

**AmICitedEshopSettingsResponse**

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

# **importEshopCustomCosts**
> AmICitedEshopProductCostImportResponse importEshopCustomCosts()

Replace the domain\'s custom costs with an uploaded file.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let file: string; //CSV matching the export\\\'s header (default to undefined)

const { status, data } = await apiInstance.importEshopCustomCosts(
    workspaceId,
    domainId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **file** | [**string**] | CSV matching the export\\\&#39;s header | defaults to undefined|


### Return type

**AmICitedEshopProductCostImportResponse**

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

# **importEshopProductCosts**
> AmICitedEshopProductCostImportResponse importEshopProductCosts()

Replace the domain\'s cost table with an uploaded file.  The whole file is read before anything is written, because the import is all-or-nothing: a partially applied cost table computes margins from a mixture of two versions with nothing recording which line came from which.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let file: string; //CSV matching the export\\\'s header (default to undefined)

const { status, data } = await apiInstance.importEshopProductCosts(
    workspaceId,
    domainId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **file** | [**string**] | CSV matching the export\\\&#39;s header | defaults to undefined|


### Return type

**AmICitedEshopProductCostImportResponse**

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

# **importMarketingChannelDays**
> AmICitedMarketingChannelDayImportResponse importMarketingChannelDays()

Replace a channel\'s daily rows over the dates the file covers.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let channelId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let file: string; //CSV: date, spend, and optionally sub_label, clicks, ... (default to undefined)

const { status, data } = await apiInstance.importMarketingChannelDays(
    channelId,
    workspaceId,
    domainId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **channelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **file** | [**string**] | CSV: date, spend, and optionally sub_label, clicks, ... | defaults to undefined|


### Return type

**AmICitedMarketingChannelDayImportResponse**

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

# **importMarketingChannels**
> AmICitedEshopProductCostImportResponse importMarketingChannels()

Create or update channels from a list file, matched by name.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let file: string; //CSV: name, kind, optional ad_platform (default to undefined)

const { status, data } = await apiInstance.importMarketingChannels(
    workspaceId,
    domainId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **file** | [**string**] | CSV: name, kind, optional ad_platform | defaults to undefined|


### Return type

**AmICitedEshopProductCostImportResponse**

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

# **listEshopCostInputs**
> Array<AmICitedEshopCostInputsResponse> listEshopCostInputs()

List every cost-input period for a domain, oldest first.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopCostInputs(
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

**Array<AmICitedEshopCostInputsResponse>**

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

# **listEshopCostsInForce**
> Array<AmICitedEshopProductCostInForceResponse> listEshopCostsInForce()

List each product\'s cost as it stands today, one row per product.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopCostsInForce(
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

**Array<AmICitedEshopProductCostInForceResponse>**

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

# **listEshopCostsOverlapping**
> Array<AmICitedEshopProductCostResponse> listEshopCostsOverlapping()

List every cost period touching a window, for the per-product charts.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let start: string; //First day of the window (default to undefined)
let end: string; //Last day of the window (default to undefined)

const { status, data } = await apiInstance.listEshopCostsOverlapping(
    workspaceId,
    domainId,
    start,
    end
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **start** | [**string**] | First day of the window | defaults to undefined|
| **end** | [**string**] | Last day of the window | defaults to undefined|


### Return type

**Array<AmICitedEshopProductCostResponse>**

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

# **listEshopCurrencies**
> Array<AmICitedEshopCurrencyResponse> listEshopCurrencies()

List every published currency with its history over a window.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let start: string; //First day of the window (optional) (default to undefined)
let end: string; //Last day of the window (optional) (default to undefined)
let comparisonEnd: string; //Last day of the period rates are compared against (optional) (default to undefined)

const { status, data } = await apiInstance.listEshopCurrencies(
    workspaceId,
    domainId,
    start,
    end,
    comparisonEnd
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **start** | [**string**] | First day of the window | (optional) defaults to undefined|
| **end** | [**string**] | Last day of the window | (optional) defaults to undefined|
| **comparisonEnd** | [**string**] | Last day of the period rates are compared against | (optional) defaults to undefined|


### Return type

**Array<AmICitedEshopCurrencyResponse>**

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

# **listEshopCustomCosts**
> Array<AmICitedEshopCustomCostResponse> listEshopCustomCosts()

List every cost no order line explains.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopCustomCosts(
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

**Array<AmICitedEshopCustomCostResponse>**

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

# **listEshopPaymentMap**
> Array<AmICitedEshopPaymentMapResponse> listEshopPaymentMap()

List every mapped payment method for a domain.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopPaymentMap(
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

**Array<AmICitedEshopPaymentMapResponse>**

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

# **listEshopProductCosts**
> AmICitedEshopProductCostsPageResponse listEshopProductCosts()

List one page of purchase costs with the total row count.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listEshopProductCosts(
    workspaceId,
    domainId,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedEshopProductCostsPageResponse**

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

# **listEshopProfitPlans**
> Array<AmICitedEshopProfitPlanResponse> listEshopProfitPlans()

List every profit-plan period for a domain, oldest first.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopProfitPlans(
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

**Array<AmICitedEshopProfitPlanResponse>**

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

# **listEshopStatusMap**
> Array<AmICitedEshopStatusMapResponse> listEshopStatusMap()

List every mapped order status for a domain.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listEshopStatusMap(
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

**Array<AmICitedEshopStatusMapResponse>**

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

# **listMarketingChannelDays**
> Array<AmICitedMarketingChannelDayResponse> listMarketingChannelDays()

List every imported daily row of one channel, oldest first.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let channelId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listMarketingChannelDays(
    channelId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **channelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**Array<AmICitedMarketingChannelDayResponse>**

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

# **listMarketingChannels**
> Array<AmICitedMarketingChannelResponse> listMarketingChannels()

List the domain\'s custom marketing channels.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.listMarketingChannels(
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

**Array<AmICitedMarketingChannelResponse>**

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

# **setEshopCustomerIdentity**
> AmICitedEshopSettingsResponse setEshopCustomerIdentity(amICitedEshopCustomerIdentityRequest)

Record whether this shop\'s customers may be stored as themselves.  Separate from the settings PUT because it is answered while the shop is being connected, before a reporting currency exists to send with it.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopCustomerIdentityRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopCustomerIdentityRequest: AmICitedEshopCustomerIdentityRequest; //

const { status, data } = await apiInstance.setEshopCustomerIdentity(
    workspaceId,
    domainId,
    amICitedEshopCustomerIdentityRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopCustomerIdentityRequest** | **AmICitedEshopCustomerIdentityRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopSettingsResponse**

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

# **setEshopProductCost**
> AmICitedEshopProductCostResponse setEshopProductCost(amICitedEshopProductCostSetRequest)

Record what a product costs from today, keeping what it cost before.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopProductCostSetRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopProductCostSetRequest: AmICitedEshopProductCostSetRequest; //

const { status, data } = await apiInstance.setEshopProductCost(
    workspaceId,
    domainId,
    amICitedEshopProductCostSetRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopProductCostSetRequest** | **AmICitedEshopProductCostSetRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopProductCostResponse**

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

# **setEshopProductCosts**
> AmICitedEshopProductCostBatchResponse setEshopProductCosts(amICitedEshopProductCostBatchRequest)

Record several products\' costs from today, keeping their history.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopProductCostBatchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopProductCostBatchRequest: AmICitedEshopProductCostBatchRequest; //

const { status, data } = await apiInstance.setEshopProductCosts(
    workspaceId,
    domainId,
    amICitedEshopProductCostBatchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopProductCostBatchRequest** | **AmICitedEshopProductCostBatchRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopProductCostBatchResponse**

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

# **updateEshopSettings**
> AmICitedEshopSettingsResponse updateEshopSettings(amICitedEshopSettingsUpdateRequest)

Set a domain\'s reporting currency and exchange rates.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopSettingsUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopSettingsUpdateRequest: AmICitedEshopSettingsUpdateRequest; //

const { status, data } = await apiInstance.updateEshopSettings(
    workspaceId,
    domainId,
    amICitedEshopSettingsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopSettingsUpdateRequest** | **AmICitedEshopSettingsUpdateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopSettingsResponse**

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

# **upsertEshopCostInputs**
> AmICitedEshopCostInputsResponse upsertEshopCostInputs(amICitedEshopCostInputsUpsertRequest)

Create or replace one cost-input period.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopCostInputsUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopCostInputsUpsertRequest: AmICitedEshopCostInputsUpsertRequest; //

const { status, data } = await apiInstance.upsertEshopCostInputs(
    workspaceId,
    domainId,
    amICitedEshopCostInputsUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopCostInputsUpsertRequest** | **AmICitedEshopCostInputsUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopCostInputsResponse**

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

# **upsertEshopCustomCost**
> AmICitedEshopCustomCostResponse upsertEshopCustomCost(amICitedEshopCustomCostUpsertRequest)

Create or edit one custom cost.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopCustomCostUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopCustomCostUpsertRequest: AmICitedEshopCustomCostUpsertRequest; //

const { status, data } = await apiInstance.upsertEshopCustomCost(
    workspaceId,
    domainId,
    amICitedEshopCustomCostUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopCustomCostUpsertRequest** | **AmICitedEshopCustomCostUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopCustomCostResponse**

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

# **upsertEshopPaymentMap**
> Array<AmICitedEshopPaymentMapResponse> upsertEshopPaymentMap(amICitedEshopPaymentMapUpsertRequest)

Create or replace mapped payment methods for one platform.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopPaymentMapUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopPaymentMapUpsertRequest: AmICitedEshopPaymentMapUpsertRequest; //

const { status, data } = await apiInstance.upsertEshopPaymentMap(
    workspaceId,
    domainId,
    amICitedEshopPaymentMapUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopPaymentMapUpsertRequest** | **AmICitedEshopPaymentMapUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**Array<AmICitedEshopPaymentMapResponse>**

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

# **upsertEshopProductCost**
> AmICitedEshopProductCostResponse upsertEshopProductCost(amICitedEshopProductCostUpsertRequest)

Create or replace one product\'s cost for one period.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopProductCostUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopProductCostUpsertRequest: AmICitedEshopProductCostUpsertRequest; //

const { status, data } = await apiInstance.upsertEshopProductCost(
    workspaceId,
    domainId,
    amICitedEshopProductCostUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopProductCostUpsertRequest** | **AmICitedEshopProductCostUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopProductCostResponse**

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

# **upsertEshopProfitPlan**
> AmICitedEshopProfitPlanResponse upsertEshopProfitPlan(amICitedEshopProfitPlanUpsertRequest)

Create or replace one profit-plan period.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopProfitPlanUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopProfitPlanUpsertRequest: AmICitedEshopProfitPlanUpsertRequest; //

const { status, data } = await apiInstance.upsertEshopProfitPlan(
    workspaceId,
    domainId,
    amICitedEshopProfitPlanUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopProfitPlanUpsertRequest** | **AmICitedEshopProfitPlanUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedEshopProfitPlanResponse**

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

# **upsertEshopStatusMap**
> Array<AmICitedEshopStatusMapResponse> upsertEshopStatusMap(amICitedEshopStatusMapUpsertRequest)

Create or replace mapped order statuses for one platform.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedEshopStatusMapUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedEshopStatusMapUpsertRequest: AmICitedEshopStatusMapUpsertRequest; //

const { status, data } = await apiInstance.upsertEshopStatusMap(
    workspaceId,
    domainId,
    amICitedEshopStatusMapUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedEshopStatusMapUpsertRequest** | **AmICitedEshopStatusMapUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**Array<AmICitedEshopStatusMapResponse>**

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

# **upsertMarketingChannel**
> AmICitedMarketingChannelResponse upsertMarketingChannel(amICitedMarketingChannelUpsertRequest)

Create or edit one marketing channel.

### Example

```typescript
import {
    AmICitedEshopSettingsApi,
    Configuration,
    AmICitedMarketingChannelUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopSettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let amICitedMarketingChannelUpsertRequest: AmICitedMarketingChannelUpsertRequest; //

const { status, data } = await apiInstance.upsertMarketingChannel(
    workspaceId,
    domainId,
    amICitedMarketingChannelUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedMarketingChannelUpsertRequest** | **AmICitedMarketingChannelUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedMarketingChannelResponse**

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

