# CreditsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getCreditBalance**](#getcreditbalance) | **GET** /v2/credits/balance | Get Credit Balance|
|[**getCreditSettings**](#getcreditsettings) | **GET** /v2/credits/settings | Get Credit Settings|
|[**getDailyChartData**](#getdailychartdata) | **POST** /v2/credits/daily/chart | Get Daily Chart Data|
|[**getDailyFlowChartData**](#getdailyflowchartdata) | **POST** /v2/credits/daily/flow_chart | Get Daily Flow Chart Data|
|[**getWorkspaceCreditBalance**](#getworkspacecreditbalance) | **GET** /v2/credits/workspace_balance | Get Workspace Credit Balance|
|[**searchCreditTransactions**](#searchcredittransactions) | **POST** /v2/credits/search | Search Credit Transactions|
|[**searchDailyCreditTransactions**](#searchdailycredittransactions) | **POST** /v2/credits/search_daily | Search Daily Credit Transactions|
|[**updateAutoRecharge**](#updateautorecharge) | **PUT** /v2/credits/auto-recharge | Update Auto Recharge|
|[**updateCreditAlert**](#updatecreditalert) | **PUT** /v2/credits/alert | Update Credit Alert|

# **getCreditBalance**
> CreditBalanceResponse getCreditBalance()

Get the credit balance for the current user.

### Example

```typescript
import {
    CreditsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

const { status, data } = await apiInstance.getCreditBalance();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**CreditBalanceResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCreditSettings**
> CreditSettingsResponse getCreditSettings()

Get the auto-recharge and low-credit alert settings of the current user.

### Example

```typescript
import {
    CreditsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

const { status, data } = await apiInstance.getCreditSettings();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**CreditSettingsResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getDailyChartData**
> CreditDailyChartResponse getDailyChartData(creditDailyChartRequest)

Get daily credit transactions aggregated for chart display.

### Example

```typescript
import {
    CreditsApi,
    Configuration,
    CreditDailyChartRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let workspaceId: string; // (default to undefined)
let creditDailyChartRequest: CreditDailyChartRequest; //

const { status, data } = await apiInstance.getDailyChartData(
    workspaceId,
    creditDailyChartRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **creditDailyChartRequest** | **CreditDailyChartRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**CreditDailyChartResponse**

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

# **getDailyFlowChartData**
> CreditDailyFlowChartResponse getDailyFlowChartData(creditDailyChartRequest)

Get per-flow ChatBot Message cost over time for the stacked chart.

### Example

```typescript
import {
    CreditsApi,
    Configuration,
    CreditDailyChartRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let workspaceId: string; // (default to undefined)
let creditDailyChartRequest: CreditDailyChartRequest; //

const { status, data } = await apiInstance.getDailyFlowChartData(
    workspaceId,
    creditDailyChartRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **creditDailyChartRequest** | **CreditDailyChartRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**CreditDailyFlowChartResponse**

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

# **getWorkspaceCreditBalance**
> CreditBalanceResponse getWorkspaceCreditBalance()

Get the credit balance for a workspace.

### Example

```typescript
import {
    CreditsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getWorkspaceCreditBalance(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**CreditBalanceResponse**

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

# **searchCreditTransactions**
> Array<CreditTransactionResponse> searchCreditTransactions(creditTransactionSearchRequest)

Search for credit transactions based on criteria.

### Example

```typescript
import {
    CreditsApi,
    Configuration,
    CreditTransactionSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let workspaceId: string; // (default to undefined)
let creditTransactionSearchRequest: CreditTransactionSearchRequest; //

const { status, data } = await apiInstance.searchCreditTransactions(
    workspaceId,
    creditTransactionSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **creditTransactionSearchRequest** | **CreditTransactionSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<CreditTransactionResponse>**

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

# **searchDailyCreditTransactions**
> Array<CreditDailyTransactionResponse> searchDailyCreditTransactions(creditDailyTransactionSearchRequest)

Search for daily credit transactions based on criteria.

### Example

```typescript
import {
    CreditsApi,
    Configuration,
    CreditDailyTransactionSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let workspaceId: string; // (default to undefined)
let creditDailyTransactionSearchRequest: CreditDailyTransactionSearchRequest; //

const { status, data } = await apiInstance.searchDailyCreditTransactions(
    workspaceId,
    creditDailyTransactionSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **creditDailyTransactionSearchRequest** | **CreditDailyTransactionSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<CreditDailyTransactionResponse>**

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

# **updateAutoRecharge**
> CreditSettingsResponse updateAutoRecharge(autoRechargeSettingsRequest)

Update the auto-recharge settings of the current user\'s account.

### Example

```typescript
import {
    CreditsApi,
    Configuration,
    AutoRechargeSettingsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let autoRechargeSettingsRequest: AutoRechargeSettingsRequest; //

const { status, data } = await apiInstance.updateAutoRecharge(
    autoRechargeSettingsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **autoRechargeSettingsRequest** | **AutoRechargeSettingsRequest**|  | |


### Return type

**CreditSettingsResponse**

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

# **updateCreditAlert**
> CreditSettingsResponse updateCreditAlert(creditAlertSettingsRequest)

Update the low-credit alert threshold of the current user\'s account balance.

### Example

```typescript
import {
    CreditsApi,
    Configuration,
    CreditAlertSettingsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CreditsApi(configuration);

let creditAlertSettingsRequest: CreditAlertSettingsRequest; //

const { status, data } = await apiInstance.updateCreditAlert(
    creditAlertSettingsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **creditAlertSettingsRequest** | **CreditAlertSettingsRequest**|  | |


### Return type

**CreditSettingsResponse**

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

