# RunnersApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteRunner**](#deleterunner) | **DELETE** /v2/runners/{runner_id} | Delete Runner|
|[**listRunners**](#listrunners) | **GET** /v2/runners/ | List Runners|
|[**registerRunner**](#registerrunner) | **POST** /v2/runners/register | Register Runner|
|[**runnerActivityEvent**](#runneractivityevent) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/event | Runner Activity Event|
|[**runnerClaim**](#runnerclaim) | **POST** /v2/runners/{runner_id}/claim | Runner Claim|
|[**runnerHeartbeat**](#runnerheartbeat) | **POST** /v2/runners/{runner_id}/heartbeat | Runner Heartbeat|
|[**runnerLog**](#runnerlog) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/log | Runner Log|
|[**runnerResult**](#runnerresult) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/result | Runner Result|

# **deleteRunner**
> Completed deleteRunner()


### Example

```typescript
import {
    RunnersApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let runnerId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteRunner(
    runnerId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listRunners**
> RunnerListResponse listRunners()


### Example

```typescript
import {
    RunnersApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listRunners(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**RunnerListResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **registerRunner**
> RunnerRegisterResponse registerRunner(runnerRegisterRequest)

Bootstrap a new runner.  The daemon first completes a normal PKCE login (`/v2/auth/oauth/_*`) and arrives here holding a user-scoped Bearer token. This endpoint creates the runner row, issues a fresh OAuth2 token pair tagged with the new `runner_id`, **revokes the bootstrap token**, and returns the runner-scoped pair. The daemon overwrites its on-disk config with those tokens and uses them for every subsequent call.

### Example

```typescript
import {
    RunnersApi,
    Configuration,
    RunnerRegisterRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let workspaceId: string; // (default to undefined)
let runnerRegisterRequest: RunnerRegisterRequest; //

const { status, data } = await apiInstance.registerRunner(
    workspaceId,
    runnerRegisterRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerRegisterRequest** | **RunnerRegisterRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**RunnerRegisterResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runnerActivityEvent**
> runnerActivityEvent(runnerActivityEventRequest)

Stream a tool-call / thinking activity event into the run transcript.  Unlike `/log`, these carry no issue-thread value, so they are recorded only as flow_events for the Runs-tab timeline + transcript (#6375 Tier 2), not as issue comments. Uses its OWN rate-limit bucket (not `log`\'s) so the ~10x-higher activity volume can\'t starve the human-readable comment thread that `/log` feeds; refreshes the same stall watchdog so a tool-heavy run with little prose isn\'t reaped.

### Example

```typescript
import {
    RunnersApi,
    Configuration,
    RunnerActivityEventRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let runnerId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let runnerActivityEventRequest: RunnerActivityEventRequest; //

const { status, data } = await apiInstance.runnerActivityEvent(
    runnerId,
    issueId,
    runnerActivityEventRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerActivityEventRequest** | **RunnerActivityEventRequest**|  | |
| **runnerId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runnerClaim**
> RunnerClaimResponse runnerClaim()

Short-poll: pop one task off this runner\'s Redis queue.  Returns 204 No Content when the queue is empty (daemons sleep ~5s between polls). When a task is returned, the daemon is responsible for eventually calling `/result` — there is no per-task lease, so a runner crash mid-task results in the task being reaped by the stalled-task watchdog rather than re-claimed.

### Example

```typescript
import {
    RunnersApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let runnerId: string; // (default to undefined)

const { status, data } = await apiInstance.runnerClaim(
    runnerId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerId** | [**string**] |  | defaults to undefined|


### Return type

**RunnerClaimResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runnerHeartbeat**
> runnerHeartbeat(runnerHeartbeatRequest)

Daemon liveness ping. Refreshes `runners.last_seen_at` so the picker UI can grey out runners that haven\'t checked in recently.

### Example

```typescript
import {
    RunnersApi,
    Configuration,
    RunnerHeartbeatRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let runnerId: string; // (default to undefined)
let runnerHeartbeatRequest: RunnerHeartbeatRequest; //

const { status, data } = await apiInstance.runnerHeartbeat(
    runnerId,
    runnerHeartbeatRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerHeartbeatRequest** | **RunnerHeartbeatRequest**|  | |
| **runnerId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runnerLog**
> runnerLog(runnerLogRequest)

Append a `runner_log`-typed comment AND refresh the stall watchdog.  The issue is looked up by `issue_id` alone (without workspace_id) on purpose — workspace lookup would require an extra round-trip and the `runner_id` check on the bearer token already constrains the caller to their own workspace via the runners table.

### Example

```typescript
import {
    RunnersApi,
    Configuration,
    RunnerLogRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let runnerId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let runnerLogRequest: RunnerLogRequest; //

const { status, data } = await apiInstance.runnerLog(
    runnerId,
    issueId,
    runnerLogRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerLogRequest** | **RunnerLogRequest**|  | |
| **runnerId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **runnerResult**
> runnerResult(runnerResultRequest)

Terminal report from the runner. Flips status, appends summary.

### Example

```typescript
import {
    RunnersApi,
    Configuration,
    RunnerResultRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new RunnersApi(configuration);

let runnerId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let runnerResultRequest: RunnerResultRequest; //

const { status, data } = await apiInstance.runnerResult(
    runnerId,
    issueId,
    runnerResultRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **runnerResultRequest** | **RunnerResultRequest**|  | |
| **runnerId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

