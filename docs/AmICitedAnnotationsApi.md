# AmICitedAnnotationsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkMutateAnnotations**](#bulkmutateannotations) | **POST** /v2/amicited/annotations/bulk | Bulk Mutate Annotations|
|[**closeAnnotation**](#closeannotation) | **POST** /v2/amicited/annotations/{annotation_id}/close | Close Annotation|
|[**createAnnotation**](#createannotation) | **POST** /v2/amicited/annotations | Create Annotation|
|[**deleteAnnotation**](#deleteannotation) | **DELETE** /v2/amicited/annotations/{annotation_id} | Delete Annotation|
|[**getAnnotation**](#getannotation) | **GET** /v2/amicited/annotations/{annotation_id} | Get Annotation|
|[**getAnnotationBehaviour**](#getannotationbehaviour) | **GET** /v2/amicited/annotations/{annotation_id}/behaviour | Get Annotation Behaviour|
|[**getAnnotationMetricRegistry**](#getannotationmetricregistry) | **GET** /v2/amicited/annotations/metric-registry | Get Annotation Metric Registry|
|[**getAnnotationOverlay**](#getannotationoverlay) | **GET** /v2/amicited/annotations/overlay | Get Annotation Overlay|
|[**getAnnotationProgress**](#getannotationprogress) | **GET** /v2/amicited/annotations/{annotation_id}/progress | Get Annotation Progress|
|[**getAnnotationSparklines**](#getannotationsparklines) | **GET** /v2/amicited/annotations/sparklines | Get Annotation Sparklines|
|[**listAnnotations**](#listannotations) | **GET** /v2/amicited/annotations | List Annotations|
|[**reopenAnnotation**](#reopenannotation) | **POST** /v2/amicited/annotations/{annotation_id}/reopen | Reopen Annotation|
|[**resolveAnnotationCheckpoint**](#resolveannotationcheckpoint) | **POST** /v2/amicited/annotations/{annotation_id}/checkpoints/{checkpoint_id}/resolve | Resolve Annotation Checkpoint|
|[**updateAnnotation**](#updateannotation) | **PATCH** /v2/amicited/annotations/{annotation_id} | Update Annotation|

# **bulkMutateAnnotations**
> AnnotationBulkResponse bulkMutateAnnotations(annotationBulkRequest)

Apply one mutation to a bounded annotation selection.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration,
    AnnotationBulkRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let annotationBulkRequest: AnnotationBulkRequest; //

const { status, data } = await apiInstance.bulkMutateAnnotations(
    workspaceId,
    domainId,
    annotationBulkRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationBulkRequest** | **AnnotationBulkRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationBulkResponse**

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

# **closeAnnotation**
> AnnotationDetailResponse closeAnnotation(annotationCloseRequest)

Close an annotation with a human Passed or Failed judgement.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration,
    AnnotationCloseRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let annotationCloseRequest: AnnotationCloseRequest; //

const { status, data } = await apiInstance.closeAnnotation(
    annotationId,
    workspaceId,
    domainId,
    annotationCloseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationCloseRequest** | **AnnotationCloseRequest**|  | |
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationDetailResponse**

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

# **createAnnotation**
> AnnotationDetailResponse createAnnotation(annotationCreateRequest)

Create an annotation with optional nested expectations.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration,
    AnnotationCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let annotationCreateRequest: AnnotationCreateRequest; //

const { status, data } = await apiInstance.createAnnotation(
    workspaceId,
    domainId,
    annotationCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationCreateRequest** | **AnnotationCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationDetailResponse**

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

# **deleteAnnotation**
> deleteAnnotation(annotationDeleteRequest)

Soft-delete an annotation after explicit confirmation.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration,
    AnnotationDeleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let annotationDeleteRequest: AnnotationDeleteRequest; //

const { status, data } = await apiInstance.deleteAnnotation(
    annotationId,
    workspaceId,
    domainId,
    annotationDeleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationDeleteRequest** | **AnnotationDeleteRequest**|  | |
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAnnotation**
> AnnotationDetailResponse getAnnotation()

Return complete annotation detail and history.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getAnnotation(
    annotationId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationDetailResponse**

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

# **getAnnotationBehaviour**
> AnnotationBehaviourResponse getAnnotationBehaviour()

Return Clarity visitor behaviour before and after the annotated change.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getAnnotationBehaviour(
    annotationId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationBehaviourResponse**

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

# **getAnnotationMetricRegistry**
> AnnotationMetricRegistryResponse getAnnotationMetricRegistry()

Return metrics available for this domain and scope.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let scopeType: AnnotationScopeType; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getAnnotationMetricRegistry(
    scopeType,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scopeType** | **AnnotationScopeType** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationMetricRegistryResponse**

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

# **getAnnotationOverlay**
> AnnotationOverlayResponse getAnnotationOverlay()

Return thin annotations overlapping the requested chart range and scope.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let start: string; // (default to undefined)
let end: string; // (default to undefined)
let scopeType: AnnotationScopeType; // (optional) (default to undefined)
let scopeValue: string; // (optional) (default to undefined)
let metricKeys: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getAnnotationOverlay(
    workspaceId,
    domainId,
    start,
    end,
    scopeType,
    scopeValue,
    metricKeys
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **start** | [**string**] |  | defaults to undefined|
| **end** | [**string**] |  | defaults to undefined|
| **scopeType** | **AnnotationScopeType** |  | (optional) defaults to undefined|
| **scopeValue** | [**string**] |  | (optional) defaults to undefined|
| **metricKeys** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AnnotationOverlayResponse**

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

# **getAnnotationProgress**
> AnnotationProgressResponse getAnnotationProgress()

Return read-only in-flight checkpoint timelines.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getAnnotationProgress(
    annotationId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationProgressResponse**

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

# **getAnnotationSparklines**
> AnnotationSparklinesResponse getAnnotationSparklines()

Measure a page capped at 25 annotations.  A full page costs 25 annotation progress measurements, ordinarily about one warehouse metric read per progress row. The existing optional history/context read can add another warehouse read per progress row.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let annotationId: Array<string>; // (default to undefined)

const { status, data } = await apiInstance.getAnnotationSparklines(
    workspaceId,
    domainId,
    annotationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **annotationId** | **Array&lt;string&gt;** |  | defaults to undefined|


### Return type

**AnnotationSparklinesResponse**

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

# **listAnnotations**
> AnnotationListResponse listAnnotations()

Return the filtered, paginated annotation management list.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let scopeType: AnnotationScopeType; // (optional) (default to undefined)
let scopeValue: string; // (optional) (default to undefined)
let category: AnnotationCategory; // (optional) (default to undefined)
let createdBy: string; // (optional) (default to undefined)
let metricKey: string; // (optional) (default to undefined)
let eventFrom: string; // (optional) (default to undefined)
let eventTo: string; // (optional) (default to undefined)
let evaluateFrom: string; // (optional) (default to undefined)
let evaluateTo: string; // (optional) (default to undefined)
let outcome: Array<AnnotationOutcome>; // (optional) (default to undefined)
let status: AnnotationStatus; // (optional) (default to undefined)
let result: AnnotationResult; // (optional) (default to undefined)
let needsReview: boolean; // (optional) (default to undefined)
let search: string; //Case-insensitive substring of the title or note. (optional) (default to undefined)
let sort: AnnotationSort; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listAnnotations(
    workspaceId,
    domainId,
    scopeType,
    scopeValue,
    category,
    createdBy,
    metricKey,
    eventFrom,
    eventTo,
    evaluateFrom,
    evaluateTo,
    outcome,
    status,
    result,
    needsReview,
    search,
    sort,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **scopeType** | **AnnotationScopeType** |  | (optional) defaults to undefined|
| **scopeValue** | [**string**] |  | (optional) defaults to undefined|
| **category** | **AnnotationCategory** |  | (optional) defaults to undefined|
| **createdBy** | [**string**] |  | (optional) defaults to undefined|
| **metricKey** | [**string**] |  | (optional) defaults to undefined|
| **eventFrom** | [**string**] |  | (optional) defaults to undefined|
| **eventTo** | [**string**] |  | (optional) defaults to undefined|
| **evaluateFrom** | [**string**] |  | (optional) defaults to undefined|
| **evaluateTo** | [**string**] |  | (optional) defaults to undefined|
| **outcome** | **Array&lt;AnnotationOutcome&gt;** |  | (optional) defaults to undefined|
| **status** | **AnnotationStatus** |  | (optional) defaults to undefined|
| **result** | **AnnotationResult** |  | (optional) defaults to undefined|
| **needsReview** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] | Case-insensitive substring of the title or note. | (optional) defaults to undefined|
| **sort** | **AnnotationSort** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**AnnotationListResponse**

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

# **reopenAnnotation**
> AnnotationDetailResponse reopenAnnotation()

Clear an annotation\'s human closing judgement.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.reopenAnnotation(
    annotationId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationDetailResponse**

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

# **resolveAnnotationCheckpoint**
> AnnotationDetailResponse resolveAnnotationCheckpoint(annotationResolveRequest)

Manually resolve a checkpoint while retaining its automatic result.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration,
    AnnotationResolveRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let checkpointId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let annotationResolveRequest: AnnotationResolveRequest; //

const { status, data } = await apiInstance.resolveAnnotationCheckpoint(
    annotationId,
    checkpointId,
    workspaceId,
    domainId,
    annotationResolveRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationResolveRequest** | **AnnotationResolveRequest**|  | |
| **annotationId** | [**string**] |  | defaults to undefined|
| **checkpointId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationDetailResponse**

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

# **updateAnnotation**
> AnnotationDetailResponse updateAnnotation(annotationUpdateRequest)

Edit an annotation without changing its producer identity.

### Example

```typescript
import {
    AmICitedAnnotationsApi,
    Configuration,
    AnnotationUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationsApi(configuration);

let annotationId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let annotationUpdateRequest: AnnotationUpdateRequest; //

const { status, data } = await apiInstance.updateAnnotation(
    annotationId,
    workspaceId,
    domainId,
    annotationUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **annotationUpdateRequest** | **AnnotationUpdateRequest**|  | |
| **annotationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AnnotationDetailResponse**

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

