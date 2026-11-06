# AgentTeamProjectsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**cancelChat**](#cancelchat) | **POST** /v2/projects/{project_id}/chat/{session_id}/cancel | Cancel Chat|
|[**createProject**](#createproject) | **POST** /v2/projects/create | Create Project|
|[**deleteAgentTeamProject**](#deleteagentteamproject) | **DELETE** /v2/projects/{project_id} | Delete Agent Team Project|
|[**generateSuggestions**](#generatesuggestions) | **POST** /v2/projects/{project_id}/suggestions/generate | Generate Suggestions|
|[**generateTitle**](#generatetitle) | **POST** /v2/projects/{project_id}/chat/{session_id}/generate-title | Generate Title|
|[**getProject**](#getproject) | **GET** /v2/projects/{project_id} | Get Project|
|[**getSuggestions**](#getsuggestions) | **GET** /v2/projects/{project_id}/suggestions | Get Suggestions|
|[**hitlRespond**](#hitlrespond) | **POST** /v2/projects/{project_id}/chat/{session_id}/hitl-respond | Hitl Respond|
|[**pollChat**](#pollchat) | **POST** /v2/projects/{project_id}/chat/{session_id}/events/{from_timestamp} | Poll Chat|
|[**pollGenerateAgentConfig**](#pollgenerateagentconfig) | **POST** /v2/projects/generate-agent-config/{session_id}/events/{from_timestamp} | Poll Generate Agent Config|
|[**searchProjects**](#searchprojects) | **POST** /v2/projects/ | Search Projects|
|[**startChat**](#startchat) | **POST** /v2/projects/{project_id}/chat | Start Chat|
|[**startGenerateAgentConfig**](#startgenerateagentconfig) | **POST** /v2/projects/generate-agent-config | Start Generate Agent Config|
|[**testChannelConnection**](#testchannelconnection) | **POST** /v2/projects/channels/test | Test Channel Connection|
|[**updateProject**](#updateproject) | **PUT** /v2/projects/{project_id} | Update Project|

# **cancelChat**
> Completed cancelChat()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelChat(
    projectId,
    sessionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **sessionId** | [**string**] |  | defaults to undefined|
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

# **createProject**
> AgentTeamProjectResponse createProject(agentTeamProjectCreate)


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    AgentTeamProjectCreate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let workspaceId: string; // (default to undefined)
let agentTeamProjectCreate: AgentTeamProjectCreate; //

const { status, data } = await apiInstance.createProject(
    workspaceId,
    agentTeamProjectCreate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentTeamProjectCreate** | **AgentTeamProjectCreate**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentTeamProjectResponse**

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

# **deleteAgentTeamProject**
> Completed deleteAgentTeamProject()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAgentTeamProject(
    projectId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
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

# **generateSuggestions**
> Array<SuggestionResponse> generateSuggestions()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.generateSuggestions(
    projectId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<SuggestionResponse>**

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

# **generateTitle**
> FlowSessionViewResponse generateTitle()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.generateTitle(
    projectId,
    sessionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionViewResponse**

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

# **getProject**
> AgentTeamProjectResponse getProject()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getProject(
    projectId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentTeamProjectResponse**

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

# **getSuggestions**
> Array<SuggestionResponse> getSuggestions()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getSuggestions(
    projectId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<SuggestionResponse>**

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

# **hitlRespond**
> Completed hitlRespond(hITLRespondRequest)

Respond to an HITL tool approval request from the dashboard UI.  Resumes the run\'s approval hook so the suspended supervisor step re-executes with the answer. This is durable and works across process restarts / multiple nodes.  The caller needs UPDATE permission in the workspace, and the pending request must belong to this workspace and project (#9426); otherwise it is a 404.

### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    HITLRespondRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let hITLRespondRequest: HITLRespondRequest; //

const { status, data } = await apiInstance.hitlRespond(
    projectId,
    sessionId,
    workspaceId,
    hITLRespondRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hITLRespondRequest** | **HITLRespondRequest**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **pollChat**
> Array<FlowSessionEvent> pollChat()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let sessionId: string; // (default to undefined)
let fromTimestamp: number; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.pollChat(
    projectId,
    sessionId,
    fromTimestamp,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **sessionId** | [**string**] |  | defaults to undefined|
| **fromTimestamp** | [**number**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowSessionEvent>**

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

# **pollGenerateAgentConfig**
> Array<FlowSessionEvent> pollGenerateAgentConfig()


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let sessionId: string; // (default to undefined)
let fromTimestamp: number; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.pollGenerateAgentConfig(
    sessionId,
    fromTimestamp,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionId** | [**string**] |  | defaults to undefined|
| **fromTimestamp** | [**number**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowSessionEvent>**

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

# **searchProjects**
> Array<AgentTeamProjectResponse> searchProjects(agentTeamProjectSearchRequest)


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    AgentTeamProjectSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let workspaceId: string; // (default to undefined)
let agentTeamProjectSearchRequest: AgentTeamProjectSearchRequest; //

const { status, data } = await apiInstance.searchProjects(
    workspaceId,
    agentTeamProjectSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentTeamProjectSearchRequest** | **AgentTeamProjectSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AgentTeamProjectResponse>**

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

# **startChat**
> ChatStartResponse startChat(agentTeamProjectChatRequest)


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    AgentTeamProjectChatRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentTeamProjectChatRequest: AgentTeamProjectChatRequest; //

const { status, data } = await apiInstance.startChat(
    projectId,
    workspaceId,
    agentTeamProjectChatRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentTeamProjectChatRequest** | **AgentTeamProjectChatRequest**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ChatStartResponse**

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

# **startGenerateAgentConfig**
> GenerateAgentConfigStartResponse startGenerateAgentConfig(generateAgentConfigRequest)


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    GenerateAgentConfigRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let workspaceId: string; // (default to undefined)
let generateAgentConfigRequest: GenerateAgentConfigRequest; //

const { status, data } = await apiInstance.startGenerateAgentConfig(
    workspaceId,
    generateAgentConfigRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **generateAgentConfigRequest** | **GenerateAgentConfigRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GenerateAgentConfigStartResponse**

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

# **testChannelConnection**
> ChannelTestResponse testChannelConnection(channelTestRequest)

Send a test message to the configured channel.

### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    ChannelTestRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let workspaceId: string; // (default to undefined)
let channelTestRequest: ChannelTestRequest; //

const { status, data } = await apiInstance.testChannelConnection(
    workspaceId,
    channelTestRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **channelTestRequest** | **ChannelTestRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ChannelTestResponse**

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

# **updateProject**
> AgentTeamProjectResponse updateProject(agentTeamProjectUpdate)


### Example

```typescript
import {
    AgentTeamProjectsApi,
    Configuration,
    AgentTeamProjectUpdate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AgentTeamProjectsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let agentTeamProjectUpdate: AgentTeamProjectUpdate; //

const { status, data } = await apiInstance.updateProject(
    projectId,
    workspaceId,
    agentTeamProjectUpdate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agentTeamProjectUpdate** | **AgentTeamProjectUpdate**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AgentTeamProjectResponse**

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

