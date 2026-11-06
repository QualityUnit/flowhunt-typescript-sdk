# RunnerResultRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** | Terminal status the runner is reporting. Must be one of &#x60;done&#x60;, &#x60;failed&#x60;, &#x60;human_input_needed&#x60;. The runner cannot park a task back in &#x60;open&#x60; or &#x60;in_progress&#x60; via this endpoint. | [default to undefined]
**summary** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { RunnerResultRequest } from 'flowhunt';

const instance: RunnerResultRequest = {
    status,
    summary,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
