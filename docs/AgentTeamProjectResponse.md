# AgentTeamProjectResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Project ID | [default to undefined]
**name** | **string** | Project name | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**specification** | **string** |  | [optional] [default to undefined]
**agents_spec** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**suggestions** | **Array&lt;{ [key: string]: any; } | null&gt;** |  | [optional] [default to undefined]
**color** | **string** |  | [optional] [default to undefined]
**icon** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**channel_spec** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**created_at** | **string** | Created at | [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]
**last_visited** | **string** |  | [optional] [default to undefined]
**max_task_concurrency** | **number** |  | [optional] [default to undefined]
**hitl_mode** | **string** | Tool approval mode: \&#39;disabled\&#39;, \&#39;side_effects_only\&#39;, or \&#39;all_third_party\&#39; | [optional] [default to 'disabled']
**hitl_approved_tools** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**model_options** | **{ [key: string]: Array&lt;string&gt;; }** |  | [optional] [default to undefined]
**reasoning_effort_options** | **{ [key: string]: Array&lt;string&gt;; }** |  | [optional] [default to undefined]
**sandbox_enabled** | **boolean** | Whether agents run inside an isolated sandbox container. | [optional] [default to false]
**sandbox_clone_url** | **string** |  | [optional] [default to undefined]
**sandbox_clone_ref** | **string** |  | [optional] [default to undefined]
**runner_priority** | [**Array&lt;RunnerPriorityEntryResponse&gt;**](RunnerPriorityEntryResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AgentTeamProjectResponse } from 'flowhunt';

const instance: AgentTeamProjectResponse = {
    id,
    name,
    description,
    specification,
    agents_spec,
    suggestions,
    color,
    icon,
    image_url,
    channel_spec,
    created_at,
    updated_at,
    last_visited,
    max_task_concurrency,
    hitl_mode,
    hitl_approved_tools,
    model_options,
    reasoning_effort_options,
    sandbox_enabled,
    sandbox_clone_url,
    sandbox_clone_ref,
    runner_priority,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
