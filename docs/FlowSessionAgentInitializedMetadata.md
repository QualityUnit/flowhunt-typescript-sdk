# FlowSessionAgentInitializedMetadata

Metadata for agent initialized events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_name** | **string** | Name of the agent | [default to undefined]
**agent_type** | **string** | Agent type: supervisor, lead, or worker | [default to undefined]
**model** | **string** | LLM model name used by the agent | [default to undefined]

## Example

```typescript
import { FlowSessionAgentInitializedMetadata } from 'flowhunt';

const instance: FlowSessionAgentInitializedMetadata = {
    agent_name,
    agent_type,
    model,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
