# RunnerActivityEventRequest

Activity event streamed by the local runner daemon to `/event`.  A `tool` event maps to a `v3_tool_call_end` flow_event and a `thinking` event to an `agent_cot` flow_event, so the Runs-tab timeline/transcript render local-runner activity the same way it renders cloud runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** | Activity kind: &#x60;tool&#x60; (a tool call) or &#x60;thinking&#x60; (reasoning). | [default to undefined]
**tool** | **string** |  | [optional] [default to undefined]
**detail** | **string** |  | [optional] [default to undefined]
**text** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { RunnerActivityEventRequest } from 'flowhunt';

const instance: RunnerActivityEventRequest = {
    kind,
    tool,
    detail,
    text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
