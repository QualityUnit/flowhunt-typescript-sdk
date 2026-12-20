# FlowInvokeSyncRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**human_input** | **string** | The human input | [default to undefined]
**variables** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**timeout_seconds** | **number** | How long to wait for the run to finish, a whole number of seconds from 1 to 120. When it passes, the run is cancelled and the response is HTTP 504. | [optional] [default to 120]

## Example

```typescript
import { FlowInvokeSyncRequest } from 'flowhunt';

const instance: FlowInvokeSyncRequest = {
    human_input,
    variables,
    timeout_seconds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
