# AmICitedDirectoriesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getDirectoryTree**](#getdirectorytree) | **GET** /v2/amicited/directories | Get Directory Tree|

# **getDirectoryTree**
> AmICitedDirectoryTreeResponse getDirectoryTree()

Return one level of the site\'s directory tree, across every search engine.  One level per call rather than the whole tree: a client asks for the root, then for the children of whatever the user opened, and each row\'s ``has_children`` says whether opening it will return anything. A subtree read is a range scan over that subtree\'s clustered directory prefix, so expanding a deep node costs what that node holds rather than what the site does.

### Example

```typescript
import {
    AmICitedDirectoriesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDirectoriesApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let depth: number; // (optional) (default to undefined)
let sortBy: DirectoryTreeSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getDirectoryTree(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    directory,
    depth,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **depth** | [**number**] |  | (optional) defaults to undefined|
| **sortBy** | **DirectoryTreeSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedDirectoryTreeResponse**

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

