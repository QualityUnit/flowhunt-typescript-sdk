# AmICitedPromptsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**analyzeAmicitedPromptCoverageOwner**](#analyzeamicitedpromptcoverageowner) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/analyze-owner | Analyze Amicited Prompt Coverage Owner|
|[**clearAmicitedPromptCoverageOwner**](#clearamicitedpromptcoverageowner) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Clear Amicited Prompt Coverage Owner|
|[**createAmicitedPrompt**](#createamicitedprompt) | **POST** /v2/amicited/prompts/ | Create Amicited Prompt|
|[**createAmicitedPromptsBulk**](#createamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk | Create Amicited Prompts Bulk|
|[**deleteAmicitedPrompt**](#deleteamicitedprompt) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Delete Amicited Prompt|
|[**deleteAmicitedPromptsBulk**](#deleteamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk-delete | Delete Amicited Prompts Bulk|
|[**exportAmicitedPrompt**](#exportamicitedprompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/export | Export Amicited Prompt|
|[**generateAmicitedPromptFanout**](#generateamicitedpromptfanout) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/generate | Generate Amicited Prompt Fanout|
|[**generateAmicitedPromptsFromUrl**](#generateamicitedpromptsfromurl) | **POST** /v2/amicited/prompts/generate-from-url | Generate Amicited Prompts From Url|
|[**getAmicitedPrompt**](#getamicitedprompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Get Amicited Prompt|
|[**getAmicitedPromptCoverage**](#getamicitedpromptcoverage) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage | Get Amicited Prompt Coverage|
|[**getAmicitedPromptFanout**](#getamicitedpromptfanout) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out | Get Amicited Prompt Fanout|
|[**getAmicitedPromptFanoutHistory**](#getamicitedpromptfanouthistory) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/history | Get Amicited Prompt Fanout History|
|[**getAmicitedPromptMonitoringForecast**](#getamicitedpromptmonitoringforecast) | **GET** /v2/amicited/prompts/monitoring/forecast | Get Amicited Prompt Monitoring Forecast|
|[**getAmicitedPromptsCsvExportStatus**](#getamicitedpromptscsvexportstatus) | **GET** /v2/amicited/prompts/export-csv/{task_id} | Get Amicited Prompts Csv Export Status|
|[**listAmicitedPromptArticles**](#listamicitedpromptarticles) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/articles | List Amicited Prompt Articles|
|[**listAmicitedPromptFanoutSuggestions**](#listamicitedpromptfanoutsuggestions) | **GET** /v2/amicited/domains/{domain_id}/prompts/fan-out-suggestions | List Amicited Prompt Fanout Suggestions|
|[**listAmicitedPrompts**](#listamicitedprompts) | **GET** /v2/amicited/prompts/ | List Amicited Prompts|
|[**listAmicitedProviders**](#listamicitedproviders) | **GET** /v2/amicited/prompts/providers | List Amicited Providers|
|[**lookupAmicitedPrompts**](#lookupamicitedprompts) | **POST** /v2/amicited/prompts/bulk-lookup | Lookup Amicited Prompts|
|[**previewAmicitedPromptMonitoringChange**](#previewamicitedpromptmonitoringchange) | **POST** /v2/amicited/prompts/monitoring/forecast | Preview Amicited Prompt Monitoring Change|
|[**recomputeAmicitedPromptCoverage**](#recomputeamicitedpromptcoverage) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/recompute | Recompute Amicited Prompt Coverage|
|[**reprocessAmicitedPrompt**](#reprocessamicitedprompt) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/reprocess | Reprocess Amicited Prompt|
|[**reprocessAmicitedPromptsBulk**](#reprocessamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk-reprocess | Reprocess Amicited Prompts Bulk|
|[**setAmicitedPromptCoverageOwner**](#setamicitedpromptcoverageowner) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Set Amicited Prompt Coverage Owner|
|[**setAmicitedPromptsCountryBulk**](#setamicitedpromptscountrybulk) | **POST** /v2/amicited/prompts/bulk-country | Set Amicited Prompts Country Bulk|
|[**setAmicitedPromptsProvidersBulk**](#setamicitedpromptsprovidersbulk) | **POST** /v2/amicited/prompts/bulk-providers | Set Amicited Prompts Providers Bulk|
|[**setAmicitedPromptsScheduleBulk**](#setamicitedpromptsschedulebulk) | **POST** /v2/amicited/prompts/bulk-schedule | Set Amicited Prompts Schedule Bulk|
|[**setAmicitedPromptsTagBulk**](#setamicitedpromptstagbulk) | **POST** /v2/amicited/prompts/bulk-tag | Set Amicited Prompts Tag Bulk|
|[**startAmicitedPromptsCsvExport**](#startamicitedpromptscsvexport) | **POST** /v2/amicited/prompts/export-csv | Start Amicited Prompts Csv Export|
|[**updateAmicitedPrompt**](#updateamicitedprompt) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Update Amicited Prompt|

# **analyzeAmicitedPromptCoverageOwner**
> PromptCoverageAnalyzeOwnerResponse analyzeAmicitedPromptCoverageOwner(promptCoverageOwnerRequest)

Analyze, pin, and score one selected same-domain owner candidate.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    PromptCoverageOwnerRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let promptCoverageOwnerRequest: PromptCoverageOwnerRequest; //

const { status, data } = await apiInstance.analyzeAmicitedPromptCoverageOwner(
    promptId,
    domainId,
    workspaceId,
    promptCoverageOwnerRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptCoverageOwnerRequest** | **PromptCoverageOwnerRequest**|  | |
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**PromptCoverageAnalyzeOwnerResponse**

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

# **clearAmicitedPromptCoverageOwner**
> PromptOwnerResponse clearAmicitedPromptCoverageOwner()

Clear the pinned owner so the next recompute proposes one again.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.clearAmicitedPromptCoverageOwner(
    promptId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**PromptOwnerResponse**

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

# **createAmicitedPrompt**
> AmICitedPromptResponse createAmicitedPrompt(amICitedPromptCreateRequest)

Create an AmICited prompt.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptCreateRequest: AmICitedPromptCreateRequest; //

const { status, data } = await apiInstance.createAmicitedPrompt(
    workspaceId,
    amICitedPromptCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptCreateRequest** | **AmICitedPromptCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptResponse**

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

# **createAmicitedPromptsBulk**
> Array<AmICitedPromptResponse> createAmicitedPromptsBulk(amICitedPromptBulkCreateRequest)

Bulk-create AmICited prompts.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkCreateRequest: AmICitedPromptBulkCreateRequest; //

const { status, data } = await apiInstance.createAmicitedPromptsBulk(
    workspaceId,
    amICitedPromptBulkCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkCreateRequest** | **AmICitedPromptBulkCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AmICitedPromptResponse>**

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

# **deleteAmicitedPrompt**
> Completed deleteAmicitedPrompt()

Delete an AmICited prompt.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedPrompt(
    promptId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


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

# **deleteAmicitedPromptsBulk**
> AmICitedPromptBulkResultResponse deleteAmicitedPromptsBulk(amICitedPromptBulkDeleteRequest)

Delete many AmICited prompts at once (POST so the id list travels in the body). Returns the number of prompts actually removed.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkDeleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkDeleteRequest: AmICitedPromptBulkDeleteRequest; //

const { status, data } = await apiInstance.deleteAmicitedPromptsBulk(
    workspaceId,
    amICitedPromptBulkDeleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkDeleteRequest** | **AmICitedPromptBulkDeleteRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptBulkResultResponse**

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

# **exportAmicitedPrompt**
> AmICitedPromptExportResponse exportAmicitedPrompt()

Return the prompt\'s provider-response report as Markdown.  Single source of truth for the export document: the same server-side renderer builds the report shown in the prompt-detail Export dialog and the input document for AI Article generation.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let days: number; // (optional) (default to 30)
let startDate: string; // (optional) (default to undefined)
let endDate: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.exportAmicitedPrompt(
    promptId,
    domainId,
    workspaceId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **days** | [**number**] |  | (optional) defaults to 30|
| **startDate** | [**string**] |  | (optional) defaults to undefined|
| **endDate** | [**string**] |  | (optional) defaults to undefined|


### Return type

**AmICitedPromptExportResponse**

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

# **generateAmicitedPromptFanout**
> AmICitedFanOutGenerateResponse generateAmicitedPromptFanout(amICitedFanOutGenerateRequest)

Enqueue async (re)generation of the prompt\'s fan-out queries.  Returns 202 immediately; generation runs in a singleton Celery task so the request never blocks on the LLM flow. ``regenerate=true`` drops the existing fan-out and rebuilds it; the default is a no-op when fan-out already exists.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedFanOutGenerateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let amICitedFanOutGenerateRequest: AmICitedFanOutGenerateRequest; //

const { status, data } = await apiInstance.generateAmicitedPromptFanout(
    promptId,
    domainId,
    workspaceId,
    amICitedFanOutGenerateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedFanOutGenerateRequest** | **AmICitedFanOutGenerateRequest**|  | |
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedFanOutGenerateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generateAmicitedPromptsFromUrl**
> AmICitedPromptSuggestionsResponse generateAmicitedPromptsFromUrl(amICitedPromptGenerateRequest)

Generate prompt suggestions from a page\'s HTML (not persisted).  On any fetch/model failure we return 502 so the client can fall back to manual prompt entry.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptGenerateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptGenerateRequest: AmICitedPromptGenerateRequest; //

const { status, data } = await apiInstance.generateAmicitedPromptsFromUrl(
    workspaceId,
    amICitedPromptGenerateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptGenerateRequest** | **AmICitedPromptGenerateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptSuggestionsResponse**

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

# **getAmicitedPrompt**
> AmICitedPromptResponse getAmicitedPrompt()

Get a single AmICited prompt by ID.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAmicitedPrompt(
    promptId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptResponse**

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

# **getAmicitedPromptCoverage**
> PromptCoverageResponse getAmicitedPromptCoverage()

Return the prompt\'s owning page and per-sub-question coverage (#7665).  Reads stored semantic coverage plus cached organic query/page metrics; it never embeds and never charges. ``is_stale`` tells the client whether the semantic verdict predates the prompt, fan-out, or scoring revision.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let days: number; //Trailing window length for organic owner evidence; ignored when start_date is provided (optional) (default to 90)
let startDate: string; //First UTC day for organic owner evidence; requires end_date and overrides days (optional) (default to undefined)
let endDate: string; //Last UTC day for organic owner evidence; requires start_date (optional) (default to undefined)

const { status, data } = await apiInstance.getAmicitedPromptCoverage(
    promptId,
    domainId,
    workspaceId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **days** | [**number**] | Trailing window length for organic owner evidence; ignored when start_date is provided | (optional) defaults to 90|
| **startDate** | [**string**] | First UTC day for organic owner evidence; requires end_date and overrides days | (optional) defaults to undefined|
| **endDate** | [**string**] | Last UTC day for organic owner evidence; requires start_date | (optional) defaults to undefined|


### Return type

**PromptCoverageResponse**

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

# **getAmicitedPromptFanout**
> AmICitedFanOutResponse getAmicitedPromptFanout()

Return the prompt\'s fan-out queries and last-generated timestamp.  ``generated_at`` is null and ``queries`` empty until the fan-out has been generated (manually or after the prompt\'s providers finish).

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAmicitedPromptFanout(
    promptId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedFanOutResponse**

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

# **getAmicitedPromptFanoutHistory**
> AmICitedFanOutHistoryResponse getAmicitedPromptFanoutHistory()

Return how the prompt\'s fan-out queries moved over the selected window.  Built from the append-only fan-out records written on every scrape, so it shows sub-queries the engines have started or stopped running — which the current-set endpoint above cannot. ``queries`` is empty (not an error) for a prompt no LLM-Scraper engine has scraped in the window.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let days: number; //Window length in days; ignored when start_date and end_date are given (optional) (default to 30)
let startDate: string; //First day (UTC) of a custom range; needs end_date (optional) (default to undefined)
let endDate: string; //Last day (UTC) of a custom range of at most 3660 days; overrides days (optional) (default to undefined)

const { status, data } = await apiInstance.getAmicitedPromptFanoutHistory(
    promptId,
    domainId,
    workspaceId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **days** | [**number**] | Window length in days; ignored when start_date and end_date are given | (optional) defaults to 30|
| **startDate** | [**string**] | First day (UTC) of a custom range; needs end_date | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day (UTC) of a custom range of at most 3660 days; overrides days | (optional) defaults to undefined|


### Return type

**AmICitedFanOutHistoryResponse**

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

# **getAmicitedPromptMonitoringForecast**
> AmICitedMonitoringForecastResponse getAmicitedPromptMonitoringForecast()

Forecast prompt response usage from the real scheduler cadence.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let sort: string; // (optional) (default to 'estimated_monthly_responses')
let order: string; // (optional) (default to 'desc')

const { status, data } = await apiInstance.getAmicitedPromptMonitoringForecast(
    workspaceId,
    domainId,
    limit,
    offset,
    sort,
    order
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **sort** | [**string**] |  | (optional) defaults to 'estimated_monthly_responses'|
| **order** | [**string**] |  | (optional) defaults to 'desc'|


### Return type

**AmICitedMonitoringForecastResponse**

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

# **getAmicitedPromptsCsvExportStatus**
> TaskResponse getAmicitedPromptsCsvExportStatus()

Poll a prompt CSV export task; returns the download URL once ready.  ``domain_id`` scopes the S3-key tenant check so a leaked task id cannot be polled against a different domain.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let taskId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain ID (default to undefined)

const { status, data } = await apiInstance.getAmicitedPromptsCsvExportStatus(
    taskId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **taskId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain ID | defaults to undefined|


### Return type

**TaskResponse**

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

# **listAmicitedPromptArticles**
> AmICitedPromptArticlesResponse listAmicitedPromptArticles()

Return the articles generated from a tracked prompt (issue #6738).

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedPromptArticles(
    promptId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptArticlesResponse**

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

# **listAmicitedPromptFanoutSuggestions**
> AmICitedPromptFanOutSuggestionsResponse listAmicitedPromptFanoutSuggestions()


### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedPromptFanoutSuggestions(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptFanOutSuggestionsResponse**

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

# **listAmicitedPrompts**
> AmICitedPromptListResponse listAmicitedPrompts()

List the workspace\'s AmICited prompts for a domain.  Pass ``search`` to filter by a case-insensitive substring of the prompt text — used by the article generator\'s prompt picker over large prompt sets.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain ID (default to undefined)
let tagId: string; //Optional tag filter (optional) (default to undefined)
let search: string; //Case-insensitive substring match on prompt text (optional) (default to undefined)
let collector: 'desktop' | 'cloud'; //Only prompts AmICited Desktop checks (\'desktop\') or the cloud checks (\'cloud\'). Omit for both. On prompts-metrics it narrows the rows, not the header stats. (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.listAmicitedPrompts(
    workspaceId,
    domainId,
    tagId,
    search,
    collector,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain ID | defaults to undefined|
| **tagId** | [**string**] | Optional tag filter | (optional) defaults to undefined|
| **search** | [**string**] | Case-insensitive substring match on prompt text | (optional) defaults to undefined|
| **collector** | [**&#39;desktop&#39; | &#39;cloud&#39;**]**Array<&#39;desktop&#39; &#124; &#39;cloud&#39;>** | Only prompts AmICited Desktop checks (\&#39;desktop\&#39;) or the cloud checks (\&#39;cloud\&#39;). Omit for both. On prompts-metrics it narrows the rows, not the header stats. | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**AmICitedPromptListResponse**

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

# **listAmicitedProviders**
> AmICitedProviderListResponse listAmicitedProviders()

Return the scraper-provider registry (slug + enabled flag).  Single source of truth for the \"providers\" multi-select in the Add / Edit prompt dialogs and the bulk-edit action; served straight from ``scraper_methods.yaml`` so shipping a new provider auto-appears in the UI. ``workspace_id`` is on the path for auth-context symmetry; the registry itself is workspace-independent.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedProviders(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedProviderListResponse**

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

# **lookupAmicitedPrompts**
> AmICitedPromptListResponse lookupAmicitedPrompts(amICitedPromptBulkLookupRequest)

Return which of the posted texts the domain already tracks as prompts.  A read, POSTed so the text list travels in the body like the other bulk endpoints. The reports that offer \"Track\" on their rows ask this instead of paging the prompt list, which only ever sees the newest page and so offers to track prompts the workspace already runs (issue #8732).

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkLookupRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkLookupRequest: AmICitedPromptBulkLookupRequest; //

const { status, data } = await apiInstance.lookupAmicitedPrompts(
    workspaceId,
    amICitedPromptBulkLookupRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkLookupRequest** | **AmICitedPromptBulkLookupRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptListResponse**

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

# **previewAmicitedPromptMonitoringChange**
> AmICitedMonitoringPreviewResponse previewAmicitedPromptMonitoringChange(amICitedMonitoringPreviewRequest)

Preview a monitoring change without saving or reserving quota.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedMonitoringPreviewRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let amICitedMonitoringPreviewRequest: AmICitedMonitoringPreviewRequest; //

const { status, data } = await apiInstance.previewAmicitedPromptMonitoringChange(
    amICitedMonitoringPreviewRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedMonitoringPreviewRequest** | **AmICitedMonitoringPreviewRequest**|  | |


### Return type

**AmICitedMonitoringPreviewResponse**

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

# **recomputeAmicitedPromptCoverage**
> PromptCoverageRecomputeResponse recomputeAmicitedPromptCoverage()

Re-score one prompt\'s ownership and fan-out coverage.  Scoped to a single prompt, and a no-op (``status=\"skipped\"``, no credits) when the prompt, its fan-out, the candidate pages\' vectors, and the scoring revision are all unchanged since the last run.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let force: boolean; //Re-score even when every input is already current (optional) (default to false)

const { status, data } = await apiInstance.recomputeAmicitedPromptCoverage(
    promptId,
    domainId,
    workspaceId,
    force
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **force** | [**boolean**] | Re-score even when every input is already current | (optional) defaults to false|


### Return type

**PromptCoverageRecomputeResponse**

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

# **reprocessAmicitedPrompt**
> AmICitedPromptReprocessResponse reprocessAmicitedPrompt()

Trigger an on-demand full reprocess of the prompt.  Runs the same pipeline the periodic scheduler runs for a due prompt: re-scrape every provider, after which the settle-windowed beats derive fan-out and rebuild the semantic map. Returns 202 immediately. A request while a run is already in flight is a no-op (``status=\"already_processing\"``) so repeated clicks never enqueue duplicate work.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.reprocessAmicitedPrompt(
    promptId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptReprocessResponse**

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

# **reprocessAmicitedPromptsBulk**
> AmICitedPromptBulkReprocessResponse reprocessAmicitedPromptsBulk(amICitedPromptBulkReprocessRequest)

Trigger an on-demand full reprocess of many AmICited prompts at once.  Runs the same pipeline as the single-prompt ``/{prompt_id}/reprocess`` for every selected prompt. Returns 202 immediately with how many runs were enqueued and how many prompts were skipped because a run was already in flight (or the id is not in this workspace + domain).

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkReprocessRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkReprocessRequest: AmICitedPromptBulkReprocessRequest; //

const { status, data } = await apiInstance.reprocessAmicitedPromptsBulk(
    workspaceId,
    amICitedPromptBulkReprocessRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkReprocessRequest** | **AmICitedPromptBulkReprocessRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptBulkReprocessResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setAmicitedPromptCoverageOwner**
> PromptOwnerResponse setAmicitedPromptCoverageOwner(promptCoverageOwnerRequest)

Analyze and pin the page that owns this prompt, then recompute coverage.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    PromptCoverageOwnerRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let promptCoverageOwnerRequest: PromptCoverageOwnerRequest; //

const { status, data } = await apiInstance.setAmicitedPromptCoverageOwner(
    promptId,
    domainId,
    workspaceId,
    promptCoverageOwnerRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptCoverageOwnerRequest** | **PromptCoverageOwnerRequest**|  | |
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**PromptOwnerResponse**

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

# **setAmicitedPromptsCountryBulk**
> AmICitedPromptBulkCountryResponse setAmicitedPromptsCountryBulk(amICitedPromptBulkCountryRequest)

Move many AmICited prompts to another tracking country. Prompts that already exist in that country are left in place and returned as skipped.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkCountryRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkCountryRequest: AmICitedPromptBulkCountryRequest; //

const { status, data } = await apiInstance.setAmicitedPromptsCountryBulk(
    workspaceId,
    amICitedPromptBulkCountryRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkCountryRequest** | **AmICitedPromptBulkCountryRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptBulkCountryResponse**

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

# **setAmicitedPromptsProvidersBulk**
> AmICitedPromptBulkResultResponse setAmicitedPromptsProvidersBulk(amICitedPromptBulkProvidersRequest)

Set the scraper-provider allow-list on many AmICited prompts at once.  ``providers=null`` clears the list (falls back to \"all currently enabled providers\"); an empty list is rejected. Returns the number of prompts actually updated.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkProvidersRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkProvidersRequest: AmICitedPromptBulkProvidersRequest; //

const { status, data } = await apiInstance.setAmicitedPromptsProvidersBulk(
    workspaceId,
    amICitedPromptBulkProvidersRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkProvidersRequest** | **AmICitedPromptBulkProvidersRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptBulkResultResponse**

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

# **setAmicitedPromptsScheduleBulk**
> AmICitedPromptBulkResultResponse setAmicitedPromptsScheduleBulk(amICitedPromptBulkScheduleRequest)

Set the scan schedule (how often the prompt is re-scanned) on many AmICited prompts at once. Returns the number of prompts actually updated.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkScheduleRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkScheduleRequest: AmICitedPromptBulkScheduleRequest; //

const { status, data } = await apiInstance.setAmicitedPromptsScheduleBulk(
    workspaceId,
    amICitedPromptBulkScheduleRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkScheduleRequest** | **AmICitedPromptBulkScheduleRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptBulkResultResponse**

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

# **setAmicitedPromptsTagBulk**
> AmICitedPromptBulkResultResponse setAmicitedPromptsTagBulk(amICitedPromptBulkTagRequest)

Assign (or clear, with ``tag_id=null``) a tag on many AmICited prompts at once. Returns the number of prompts actually updated.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptBulkTagRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptBulkTagRequest: AmICitedPromptBulkTagRequest; //

const { status, data } = await apiInstance.setAmicitedPromptsTagBulk(
    workspaceId,
    amICitedPromptBulkTagRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptBulkTagRequest** | **AmICitedPromptBulkTagRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptBulkResultResponse**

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

# **startAmicitedPromptsCsvExport**
> TaskResponse startAmicitedPromptsCsvExport(amICitedPromptExportCsvRequest)

Start an async CSV export of the domain\'s tracked prompts.  Returns a task id the client polls at ``GET /export-csv/{task_id}``. The export streams only Postgres data (prompt fields + tag names) so it scales to large domains without expensive Elasticsearch reads. Optional ``tag_id``/``country``/``search`` filters mirror the dashboard view.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptExportCsvRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedPromptExportCsvRequest: AmICitedPromptExportCsvRequest; //

const { status, data } = await apiInstance.startAmicitedPromptsCsvExport(
    workspaceId,
    amICitedPromptExportCsvRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptExportCsvRequest** | **AmICitedPromptExportCsvRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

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

# **updateAmicitedPrompt**
> AmICitedPromptResponse updateAmicitedPrompt(amICitedPromptUpdateRequest)

Update an AmICited prompt.

### Example

```typescript
import {
    AmICitedPromptsApi,
    Configuration,
    AmICitedPromptUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptsApi(configuration);

let promptId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let amICitedPromptUpdateRequest: AmICitedPromptUpdateRequest; //

const { status, data } = await apiInstance.updateAmicitedPrompt(
    promptId,
    domainId,
    workspaceId,
    amICitedPromptUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptUpdateRequest** | **AmICitedPromptUpdateRequest**|  | |
| **promptId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedPromptResponse**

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

