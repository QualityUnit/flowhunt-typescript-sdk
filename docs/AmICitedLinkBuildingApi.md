# AmICitedLinkBuildingApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**applyNow**](#applynow) | **POST** /v2/amicited/domains/{domain_id}/link-building/apply | Apply Now|
|[**createRule**](#createrule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules | Create Rule|
|[**deleteRule**](#deleterule) | **DELETE** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Delete Rule|
|[**deleteRulesBulk**](#deleterulesbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-delete | Delete Rules Bulk|
|[**disableSuggestion**](#disablesuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/disable | Disable Suggestion|
|[**enableSuggestion**](#enablesuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/enable | Enable Suggestion|
|[**exportPlacements**](#exportplacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements/export | Export Placements|
|[**exportRules**](#exportrules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/export | Export Rules|
|[**exportRuns**](#exportruns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs/export | Export Runs|
|[**exportSuggestions**](#exportsuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/export | Export Suggestions|
|[**generateNow**](#generatenow) | **POST** /v2/amicited/domains/{domain_id}/link-building/generate | Generate Now|
|[**getCapacity**](#getcapacity) | **GET** /v2/amicited/domains/{domain_id}/link-building/capacity | Get Capacity|
|[**getRule**](#getrule) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Get Rule|
|[**getSettings**](#getsettings) | **GET** /v2/amicited/domains/{domain_id}/link-building/settings | Get Settings|
|[**importRulesCsv**](#importrulescsv) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/import | Import Rules Csv|
|[**listLocales**](#listlocales) | **GET** /v2/amicited/domains/{domain_id}/link-building/locales | List Locales|
|[**listPlacements**](#listplacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements | List Placements|
|[**listRules**](#listrules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules | List Rules|
|[**listRuns**](#listruns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs | List Runs|
|[**listSuggestions**](#listsuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions | List Suggestions|
|[**pauseRule**](#pauserule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/pause | Pause Rule|
|[**previewUrl**](#previewurl) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/preview | Preview Url|
|[**refreshPageSuggestions**](#refreshpagesuggestions) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/pages/refresh | Refresh Page Suggestions|
|[**removeAll**](#removeall) | **POST** /v2/amicited/domains/{domain_id}/link-building/remove | Remove All|
|[**resumeRule**](#resumerule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/resume | Resume Rule|
|[**setRulesLocaleBulk**](#setruleslocalebulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-locale | Set Rules Locale Bulk|
|[**setRulesPriorityBulk**](#setrulesprioritybulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-priority | Set Rules Priority Bulk|
|[**setRulesStatusBulk**](#setrulesstatusbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-status | Set Rules Status Bulk|
|[**setSuggestionsEnabledBulk**](#setsuggestionsenabledbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/bulk-enabled | Set Suggestions Enabled Bulk|
|[**updateRule**](#updaterule) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Update Rule|
|[**updateSettings**](#updatesettings) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/settings | Update Settings|

# **applyNow**
> Completed applyNow()

Queue a full apply run over the connected shop.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.applyNow(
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

**Completed**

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

# **createRule**
> LinkRuleSchema createRule(linkRuleCreateRequest)

Create one keyword-to-URL rule.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkRuleCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkRuleCreateRequest: LinkRuleCreateRequest; //

const { status, data } = await apiInstance.createRule(
    domainId,
    workspaceId,
    linkRuleCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkRuleCreateRequest** | **LinkRuleCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleSchema**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteRule**
> Completed deleteRule()

Delete one rule.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let ruleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteRule(
    domainId,
    ruleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **ruleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Completed**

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

# **deleteRulesBulk**
> LinkRuleBulkResultResponse deleteRulesBulk(linkRuleBulkIdsRequest)

Delete many rules at once, by id or by filter (POST so the id list or filter travels in the body).

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkRuleBulkIdsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkRuleBulkIdsRequest: LinkRuleBulkIdsRequest; //

const { status, data } = await apiInstance.deleteRulesBulk(
    domainId,
    workspaceId,
    linkRuleBulkIdsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkRuleBulkIdsRequest** | **LinkRuleBulkIdsRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleBulkResultResponse**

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

# **disableSuggestion**
> AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema disableSuggestion()

Take one suggestion out of the next apply run without deleting it.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let suggestionId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.disableSuggestion(
    domainId,
    suggestionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **suggestionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema**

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

# **enableSuggestion**
> AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema enableSuggestion()

Turn one suggestion back on before the next apply run.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let suggestionId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.enableSuggestion(
    domainId,
    suggestionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **suggestionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema**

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

# **exportPlacements**
> LinkPlacementListResponse exportPlacements()

Return every placement the filter matches, unpaged, for CSV export.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let sort: LinkPlacementSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.exportPlacements(
    domainId,
    workspaceId,
    filter,
    ruleId,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **sort** | **LinkPlacementSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkPlacementListResponse**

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

# **exportRules**
> LinkRuleListResponse exportRules()

Return every rule the filter matches, unpaged, for the table\'s CSV export.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let sort: LinkRuleSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.exportRules(
    domainId,
    workspaceId,
    filter,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **sort** | **LinkRuleSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkRuleListResponse**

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

# **exportRuns**
> LinkRunListResponse exportRuns()

Return every run the filter matches, unpaged, for the table\'s CSV export.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let startedAfter: string; // (optional) (default to undefined)
let startedBefore: string; // (optional) (default to undefined)
let sort: LinkRunSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.exportRuns(
    domainId,
    workspaceId,
    filter,
    startedAfter,
    startedBefore,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **startedAfter** | [**string**] |  | (optional) defaults to undefined|
| **startedBefore** | [**string**] |  | (optional) defaults to undefined|
| **sort** | **LinkRunSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkRunListResponse**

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

# **exportSuggestions**
> LinkSuggestionListResponse exportSuggestions()

Return every suggestion the filter matches, unpaged, for CSV export.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let sort: LinkSuggestionSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.exportSuggestions(
    domainId,
    workspaceId,
    filter,
    ruleId,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **sort** | **LinkSuggestionSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkSuggestionListResponse**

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

# **generateNow**
> Completed generateNow()

Queue a walk that finds what the rules would write, without writing it.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.generateNow(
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

**Completed**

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

# **getCapacity**
> LinkRuleCapacityResponse getCapacity()

Return the workspace\'s rule count against its plan cap.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getCapacity(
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

**LinkRuleCapacityResponse**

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

# **getRule**
> LinkRuleSchema getRule()

Return one rule.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let ruleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getRule(
    domainId,
    ruleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **ruleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleSchema**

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

# **getSettings**
> LinkBuildingSettingsResponse getSettings()

Return the domain\'s link building switch, policy and counters.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getSettings(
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

**LinkBuildingSettingsResponse**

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

# **importRulesCsv**
> LinkRuleImportStartResponse importRulesCsv()

Upload a CSV of rules; insertion runs in a background Celery task.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let file: File; // (default to undefined)

const { status, data } = await apiInstance.importRulesCsv(
    domainId,
    workspaceId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **file** | [**File**] |  | defaults to undefined|


### Return type

**LinkRuleImportStartResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listLocales**
> LinkLocalesResponse listLocales()

Return the connected shop\'s locales for the rule editor\'s dropdown.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listLocales(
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

**LinkLocalesResponse**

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

# **listPlacements**
> LinkPlacementListResponse listPlacements()

Return one filtered page of the shop resources carrying links.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let sort: LinkPlacementSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listPlacements(
    domainId,
    workspaceId,
    filter,
    ruleId,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **sort** | **LinkPlacementSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkPlacementListResponse**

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

# **listRules**
> LinkRuleListResponse listRules()

Return one filtered page of a domain\'s link rules.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let sort: LinkRuleSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listRules(
    domainId,
    workspaceId,
    filter,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **sort** | **LinkRuleSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkRuleListResponse**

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

# **listRuns**
> LinkRunListResponse listRuns()

Return one filtered page of a domain\'s runs for the Runs tab.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let startedAfter: string; // (optional) (default to undefined)
let startedBefore: string; // (optional) (default to undefined)
let sort: LinkRunSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listRuns(
    domainId,
    workspaceId,
    filter,
    startedAfter,
    startedBefore,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **startedAfter** | [**string**] |  | (optional) defaults to undefined|
| **startedBefore** | [**string**] |  | (optional) defaults to undefined|
| **sort** | **LinkRunSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkRunListResponse**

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

# **listSuggestions**
> LinkSuggestionListResponse listSuggestions()

Return one filtered page of the domain\'s generated link suggestions.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let sort: LinkSuggestionSort; // (optional) (default to undefined)
let sortOrder: LinkRuleSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listSuggestions(
    domainId,
    workspaceId,
    filter,
    ruleId,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **sort** | **LinkSuggestionSort** |  | (optional) defaults to undefined|
| **sortOrder** | **LinkRuleSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**LinkSuggestionListResponse**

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

# **pauseRule**
> LinkRuleSchema pauseRule()

Take one rule out of the next apply run.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let ruleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.pauseRule(
    domainId,
    ruleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **ruleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleSchema**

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

# **previewUrl**
> LinkPreviewResponse previewUrl()

Return what the domain\'s rules would write on one page, without writing it.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let url: string; //A page of this domain to read now (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.previewUrl(
    domainId,
    url,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **url** | [**string**] | A page of this domain to read now | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPreviewResponse**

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

# **refreshPageSuggestions**
> LinkPageRefreshResponse refreshPageSuggestions(linkPageRefreshRequest)

Queue one explicit page-scoped suggestion regeneration.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkPageRefreshRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkPageRefreshRequest: LinkPageRefreshRequest; //

const { status, data } = await apiInstance.refreshPageSuggestions(
    domainId,
    workspaceId,
    linkPageRefreshRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPageRefreshRequest** | **LinkPageRefreshRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPageRefreshResponse**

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

# **removeAll**
> Completed removeAll()

Queue a run that strips every link the module wrote.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.removeAll(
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

**Completed**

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

# **resumeRule**
> LinkRuleSchema resumeRule()

Put one rule back into the next apply run.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let ruleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.resumeRule(
    domainId,
    ruleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **ruleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleSchema**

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

# **setRulesLocaleBulk**
> LinkRuleBulkResultResponse setRulesLocaleBulk(linkRuleBulkLocaleRequest)

Change the locale on many rules at once, by id or by filter; a null locale means any language.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkRuleBulkLocaleRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkRuleBulkLocaleRequest: LinkRuleBulkLocaleRequest; //

const { status, data } = await apiInstance.setRulesLocaleBulk(
    domainId,
    workspaceId,
    linkRuleBulkLocaleRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkRuleBulkLocaleRequest** | **LinkRuleBulkLocaleRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleBulkResultResponse**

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

# **setRulesPriorityBulk**
> LinkRuleBulkResultResponse setRulesPriorityBulk(linkRuleBulkPriorityRequest)

Change the priority on many rules at once, by id or by filter.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkRuleBulkPriorityRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkRuleBulkPriorityRequest: LinkRuleBulkPriorityRequest; //

const { status, data } = await apiInstance.setRulesPriorityBulk(
    domainId,
    workspaceId,
    linkRuleBulkPriorityRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkRuleBulkPriorityRequest** | **LinkRuleBulkPriorityRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleBulkResultResponse**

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

# **setRulesStatusBulk**
> LinkRuleBulkResultResponse setRulesStatusBulk(linkRuleBulkStatusRequest)

Pause or resume many rules at once, by id or by filter.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkRuleBulkStatusRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkRuleBulkStatusRequest: LinkRuleBulkStatusRequest; //

const { status, data } = await apiInstance.setRulesStatusBulk(
    domainId,
    workspaceId,
    linkRuleBulkStatusRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkRuleBulkStatusRequest** | **LinkRuleBulkStatusRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleBulkResultResponse**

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

# **setSuggestionsEnabledBulk**
> LinkSuggestionBulkResultResponse setSuggestionsEnabledBulk(linkSuggestionBulkEnabledRequest)

Enable or disable many suggestions at once, by id or by filter (POST so the id list or filter travels in the body).

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkSuggestionBulkEnabledRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkSuggestionBulkEnabledRequest: LinkSuggestionBulkEnabledRequest; //

const { status, data } = await apiInstance.setSuggestionsEnabledBulk(
    domainId,
    workspaceId,
    linkSuggestionBulkEnabledRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkSuggestionBulkEnabledRequest** | **LinkSuggestionBulkEnabledRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkSuggestionBulkResultResponse**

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

# **updateRule**
> LinkRuleSchema updateRule(linkRuleUpdateRequest)

Change one rule\'s editable fields.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkRuleUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let ruleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkRuleUpdateRequest: LinkRuleUpdateRequest; //

const { status, data } = await apiInstance.updateRule(
    domainId,
    ruleId,
    workspaceId,
    linkRuleUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkRuleUpdateRequest** | **LinkRuleUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **ruleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkRuleSchema**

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

# **updateSettings**
> LinkBuildingSettingsResponse updateSettings(linkBuildingSettingsUpdateRequest)

Turn link building on or off and change the density policy.

### Example

```typescript
import {
    AmICitedLinkBuildingApi,
    Configuration,
    LinkBuildingSettingsUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkBuildingApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkBuildingSettingsUpdateRequest: LinkBuildingSettingsUpdateRequest; //

const { status, data } = await apiInstance.updateSettings(
    domainId,
    workspaceId,
    linkBuildingSettingsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkBuildingSettingsUpdateRequest** | **LinkBuildingSettingsUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkBuildingSettingsResponse**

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

