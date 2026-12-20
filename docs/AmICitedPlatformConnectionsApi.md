# AmICitedPlatformConnectionsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**confirmImport**](#confirmimport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import | Confirm Import|
|[**createImportQuote**](#createimportquote) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-quote | Create Import Quote|
|[**deleteDomainPlatformConnection**](#deletedomainplatformconnection) | **DELETE** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Delete Domain Platform Connection|
|[**getDomainPlatformConnection**](#getdomainplatformconnection) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Get Domain Platform Connection|
|[**listAvailablePlatformResources**](#listavailableplatformresources) | **GET** /v2/amicited/platform-connections/resources/{platform} | List Available Platform Resources|
|[**listDomainPlatformConnections**](#listdomainplatformconnections) | **GET** /v2/amicited/platform-connections/domains/{domain_id} | List Domain Platform Connections|
|[**listImportOptions**](#listimportoptions) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-options | List Import Options|
|[**listMetaCampaigns**](#listmetacampaigns) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns | List Meta Campaigns|
|[**listPlatformSyncStatuses**](#listplatformsyncstatuses) | **GET** /v2/amicited/platform-connections/sync-status | List Platform Sync Statuses|
|[**previewMetaCampaigns**](#previewmetacampaigns) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns/preview | Preview Meta Campaigns|
|[**reimportHistory**](#reimporthistory) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/reimport-history | Reimport History|
|[**retryImport**](#retryimport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/retry-import | Retry Import|
|[**setMetaCampaignScope**](#setmetacampaignscope) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaign-scope | Set Meta Campaign Scope|
|[**upsertDomainPlatformConnection**](#upsertdomainplatformconnection) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Upsert Domain Platform Connection|

# **confirmImport**
> AmICitedImportQuoteResponse confirmImport(amICitedImportConfirmRequest)

Accept a quote and start the historical import it priced.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration,
    AmICitedImportConfirmRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedImportConfirmRequest: AmICitedImportConfirmRequest; //

const { status, data } = await apiInstance.confirmImport(
    domainId,
    platform,
    workspaceId,
    amICitedImportConfirmRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedImportConfirmRequest** | **AmICitedImportConfirmRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedImportQuoteResponse**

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

# **createImportQuote**
> AmICitedImportQuoteResponse createImportQuote(amICitedImportQuoteRequest)

Price the historical import a proposed mapping would run.  Takes the property the caller is about to map rather than reading a saved one: saving the mapping is what commits the workspace to daily storage charges, so the price comes first. Creating a mapping no longer starts an import on its own -- this quote, and the confirmation below, release it.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration,
    AmICitedImportQuoteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedImportQuoteRequest: AmICitedImportQuoteRequest; //

const { status, data } = await apiInstance.createImportQuote(
    domainId,
    platform,
    workspaceId,
    amICitedImportQuoteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedImportQuoteRequest** | **AmICitedImportQuoteRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedImportQuoteResponse**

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

# **deleteDomainPlatformConnection**
> deleteDomainPlatformConnection()

Remove one domain platform mapping.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteDomainPlatformConnection(
    domainId,
    platform,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **getDomainPlatformConnection**
> AmICitedPlatformConnectionResponse getDomainPlatformConnection()

Get one domain platform mapping, or null when it is unmapped.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getDomainPlatformConnection(
    domainId,
    platform,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedPlatformConnectionResponse**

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

# **listAvailablePlatformResources**
> AmICitedAvailablePlatformResourcesResponse listAvailablePlatformResources()

List live resources selectable for a platform.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listAvailablePlatformResources(
    platform,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedAvailablePlatformResourcesResponse**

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

# **listDomainPlatformConnections**
> AmICitedPlatformConnectionsResponse listDomainPlatformConnections()

List every platform mapping for a domain.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listDomainPlatformConnections(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedPlatformConnectionsResponse**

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

# **listImportOptions**
> AmICitedImportOptionsResponse listImportOptions(amICitedImportOptionsRequest)

Price every offered backfill window for a property being considered.  One provider measurement prices every option, so the picker shows real prices rather than making the user quote each window to compare them. Nothing is persisted here: only the window chosen becomes a quote.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration,
    AmICitedImportOptionsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedImportOptionsRequest: AmICitedImportOptionsRequest; //

const { status, data } = await apiInstance.listImportOptions(
    domainId,
    platform,
    workspaceId,
    amICitedImportOptionsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedImportOptionsRequest** | **AmICitedImportOptionsRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedImportOptionsResponse**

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

# **listMetaCampaigns**
> AmICitedMetaCampaignAssignmentsResponse listMetaCampaigns()

List the mapped Meta accounts\' campaigns and which domain imports each.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listMetaCampaigns(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedMetaCampaignAssignmentsResponse**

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

# **listPlatformSyncStatuses**
> AmICitedSyncReadinessResponse listPlatformSyncStatuses()

Report import status and pending marts for requested report windows.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let martTables: Array<MartTable>; // (optional) (default to undefined)
let startDate: string; // (optional) (default to undefined)
let endDate: string; // (optional) (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.listPlatformSyncStatuses(
    workspaceId,
    domainId,
    martTables,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **martTables** | **Array&lt;MartTable&gt;** |  | (optional) defaults to undefined|
| **startDate** | [**string**] |  | (optional) defaults to undefined|
| **endDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|


### Return type

**AmICitedSyncReadinessResponse**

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

# **previewMetaCampaigns**
> AmICitedMetaCampaignAssignmentsResponse previewMetaCampaigns(amICitedMetaCampaignScopeRequest)

Show how a proposed scope would assign the campaigns, without saving it.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration,
    AmICitedMetaCampaignScopeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedMetaCampaignScopeRequest: AmICitedMetaCampaignScopeRequest; //

const { status, data } = await apiInstance.previewMetaCampaigns(
    domainId,
    workspaceId,
    amICitedMetaCampaignScopeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedMetaCampaignScopeRequest** | **AmICitedMetaCampaignScopeRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedMetaCampaignAssignmentsResponse**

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

# **reimportHistory**
> reimportHistory()

Re-import a paid platform\'s whole history now, free of a quote.  For a source that reads healthy while holding gaps. Answers 409 for a platform without a history re-import and while an import is running.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.reimportHistory(
    domainId,
    platform,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **retryImport**
> retryImport()

Re-run the daily import now, free of a quote.  Only an import that failed or stopped partway can be retried; anything else answers 409.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.retryImport(
    domainId,
    platform,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **setMetaCampaignScope**
> AmICitedMetaCampaignAssignmentsResponse setMetaCampaignScope(amICitedMetaCampaignScopeRequest)

Save the scope and re-import the domain\'s Meta history under it.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration,
    AmICitedMetaCampaignScopeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedMetaCampaignScopeRequest: AmICitedMetaCampaignScopeRequest; //

const { status, data } = await apiInstance.setMetaCampaignScope(
    domainId,
    workspaceId,
    amICitedMetaCampaignScopeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedMetaCampaignScopeRequest** | **AmICitedMetaCampaignScopeRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedMetaCampaignAssignmentsResponse**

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

# **upsertDomainPlatformConnection**
> AmICitedPlatformConnectionResponse upsertDomainPlatformConnection(amICitedPlatformConnectionUpsertRequest)

Create or replace one domain platform mapping.

### Example

```typescript
import {
    AmICitedPlatformConnectionsApi,
    Configuration,
    AmICitedPlatformConnectionUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPlatformConnectionsApi(configuration);

let domainId: string; // (default to undefined)
let platform: AmICitedPlatformPath; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedPlatformConnectionUpsertRequest: AmICitedPlatformConnectionUpsertRequest; //

const { status, data } = await apiInstance.upsertDomainPlatformConnection(
    domainId,
    platform,
    workspaceId,
    amICitedPlatformConnectionUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPlatformConnectionUpsertRequest** | **AmICitedPlatformConnectionUpsertRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **AmICitedPlatformPath** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedPlatformConnectionResponse**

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

