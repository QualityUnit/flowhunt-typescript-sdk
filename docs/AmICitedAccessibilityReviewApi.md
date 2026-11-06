# AmICitedAccessibilityReviewApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**checkA11yReviewPage**](#checka11yreviewpage) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/check | Check A11Y Review Page|
|[**getA11yReviewPage**](#geta11yreviewpage) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/page | Get A11Y Review Page|
|[**listA11yReviews**](#lista11yreviews) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/pages | List A11Y Reviews|
|[**scheduleA11yReview**](#schedulea11yreview) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/schedule | Schedule A11Y Review|

# **checkA11yReviewPage**
> A11yReviewReportResponse checkA11yReviewPage()

Fetch + validate the accessibility tree of ``url`` now, and return it.

### Example

```typescript
import {
    AmICitedAccessibilityReviewApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAccessibilityReviewApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let url: string; //Page URL to (re-)review now (default to undefined)

const { status, data } = await apiInstance.checkA11yReviewPage(
    domainId,
    workspaceId,
    url
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **url** | [**string**] | Page URL to (re-)review now | defaults to undefined|


### Return type

**A11yReviewReportResponse**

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

# **getA11yReviewPage**
> A11yReviewReportResponse getA11yReviewPage()

Return the accessibility review for a page (homepage by default).

### Example

```typescript
import {
    AmICitedAccessibilityReviewApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAccessibilityReviewApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let url: string; //Page to review; defaults to the domain homepage (optional) (default to undefined)

const { status, data } = await apiInstance.getA11yReviewPage(
    domainId,
    workspaceId,
    url
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **url** | [**string**] | Page to review; defaults to the domain homepage | (optional) defaults to undefined|


### Return type

**A11yReviewReportResponse**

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

# **listA11yReviews**
> A11yReviewListResponse listA11yReviews()

Return every stored accessibility review for the domain\'s host.

### Example

```typescript
import {
    AmICitedAccessibilityReviewApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAccessibilityReviewApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listA11yReviews(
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

**A11yReviewListResponse**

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

# **scheduleA11yReview**
> A11yReviewScheduleResponse scheduleA11yReview()

Schedule an async (singleton) accessibility re-check of a page.

### Example

```typescript
import {
    AmICitedAccessibilityReviewApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAccessibilityReviewApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let url: string; //Page to re-check; defaults to the domain homepage (optional) (default to undefined)

const { status, data } = await apiInstance.scheduleA11yReview(
    domainId,
    workspaceId,
    url
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **url** | [**string**] | Page to re-check; defaults to the domain homepage | (optional) defaults to undefined|


### Return type

**A11yReviewScheduleResponse**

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

