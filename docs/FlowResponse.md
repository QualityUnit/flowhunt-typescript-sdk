# FlowResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Agent ID | [default to undefined]
**name** | **string** | Agent name | [default to undefined]
**description** | **string** | Agent description | [default to undefined]
**flow_type** | [**FlowType**](FlowType.md) | Agent type. &#x60;p&#x60; is a public agent from the FlowHunt library; &#x60;v&#x60; is a private agent that belongs to a workspace. | [default to undefined]
**component_count** | **number** | Number of components (nodes) on the published version. Edits made in the draft are not counted until the agent is published. | [default to undefined]
**executed_at** | **string** |  | [optional] [default to undefined]
**category_id** | **string** |  | [optional] [default to undefined]
**enable_cache** | **boolean** | Enable cache | [default to undefined]
**last_modified** | **string** |  | [optional] [default to undefined]
**engine_version** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowResponse } from 'flowhunt';

const instance: FlowResponse = {
    id,
    name,
    description,
    flow_type,
    component_count,
    executed_at,
    category_id,
    enable_cache,
    last_modified,
    engine_version,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
