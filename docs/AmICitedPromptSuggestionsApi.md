# AmICitedPromptSuggestionsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteAmicitedPromptSuggestion**](#deleteamicitedpromptsuggestion) | **DELETE** /v2/amicited/domains/{domain_id}/prompt-suggestions/{suggestion_id} | Delete Amicited Prompt Suggestion|
|[**listAmicitedPromptSuggestions**](#listamicitedpromptsuggestions) | **GET** /v2/amicited/prompt-suggestions | List Amicited Prompt Suggestions|
|[**recordAmicitedPromptSuggestion**](#recordamicitedpromptsuggestion) | **POST** /v2/amicited/prompt-suggestions/record | Record Amicited Prompt Suggestion|

# **deleteAmicitedPromptSuggestion**
> Completed deleteAmicitedPromptSuggestion()

Delete an AmICited prompt suggestion.

### Example

```typescript
import {
    AmICitedPromptSuggestionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptSuggestionsApi(configuration);

let suggestionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedPromptSuggestion(
    suggestionId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **suggestionId** | [**string**] |  | defaults to undefined|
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

# **listAmicitedPromptSuggestions**
> AmICitedPromptSuggestionListResponse listAmicitedPromptSuggestions()

List the AmICited prompt suggestions for a domain.

### Example

```typescript
import {
    AmICitedPromptSuggestionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptSuggestionsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain to list suggestions for (default to undefined)
let sourceType: string; //Filter by source_type (e.g. people_also_ask) (optional) (default to undefined)
let cursorCount: number; //Cursor: occurrence_count of the last item on the previous page (optional) (default to undefined)
let cursorId: string; //Cursor: suggestion_id of the last item on the previous page (optional) (default to undefined)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listAmicitedPromptSuggestions(
    workspaceId,
    domainId,
    sourceType,
    cursorCount,
    cursorId,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to list suggestions for | defaults to undefined|
| **sourceType** | [**string**] | Filter by source_type (e.g. people_also_ask) | (optional) defaults to undefined|
| **cursorCount** | [**number**] | Cursor: occurrence_count of the last item on the previous page | (optional) defaults to undefined|
| **cursorId** | [**string**] | Cursor: suggestion_id of the last item on the previous page | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedPromptSuggestionListResponse**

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

# **recordAmicitedPromptSuggestion**
> AmICitedPromptSuggestionResponse recordAmicitedPromptSuggestion(amICitedPromptSuggestionRecordRequest)

Record an occurrence of an AmICited prompt suggestion.

### Example

```typescript
import {
    AmICitedPromptSuggestionsApi,
    Configuration,
    AmICitedPromptSuggestionRecordRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPromptSuggestionsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain the suggestion belongs to (default to undefined)
let amICitedPromptSuggestionRecordRequest: AmICitedPromptSuggestionRecordRequest; //

const { status, data } = await apiInstance.recordAmicitedPromptSuggestion(
    workspaceId,
    domainId,
    amICitedPromptSuggestionRecordRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedPromptSuggestionRecordRequest** | **AmICitedPromptSuggestionRecordRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the suggestion belongs to | defaults to undefined|


### Return type

**AmICitedPromptSuggestionResponse**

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

