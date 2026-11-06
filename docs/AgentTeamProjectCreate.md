# AgentTeamProjectCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | The project name | [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**specification** | **string** |  | [optional] [default to undefined]
**color** | **string** |  | [optional] [default to undefined]
**icon** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**channel_spec** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**agents_spec** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**max_task_concurrency** | **number** |  | [optional] [default to undefined]
**hitl_mode** | **string** |  | [optional] [default to undefined]
**hitl_approved_tools** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**sandbox_enabled** | **boolean** |  | [optional] [default to undefined]
**sandbox_clone_url** | **string** |  | [optional] [default to undefined]
**sandbox_clone_ref** | **string** |  | [optional] [default to undefined]
**runner_priority** | [**Array&lt;RunnerPriorityEntry&gt;**](RunnerPriorityEntry.md) |  | [optional] [default to undefined]
**template_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AgentTeamProjectCreate } from 'flowhunt';

const instance: AgentTeamProjectCreate = {
    name,
    description,
    specification,
    color,
    icon,
    image_url,
    channel_spec,
    agents_spec,
    max_task_concurrency,
    hitl_mode,
    hitl_approved_tools,
    sandbox_enabled,
    sandbox_clone_url,
    sandbox_clone_ref,
    runner_priority,
    template_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
