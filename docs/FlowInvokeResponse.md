# FlowInvokeResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outputs** | **Array&lt;any&gt;** | Agent outputs | [default to undefined]
**credit_usage** | [**Array&lt;FlowCreditUsage&gt;**](FlowCreditUsage.md) | Agent credit usage | [default to undefined]
**ai_answer** | **string** |  | [optional] [default to undefined]
**credits** | **number** |  | [optional] [default to undefined]
**_final** | **boolean** | False while the run is still going and credits is only the spend so far; true once it finished (completed or failed) and credits is what it was charged | [optional] [default to true]
**status** | [**FlowInvokeStatus**](FlowInvokeStatus.md) |  | [optional] [default to undefined]
**error_message** | **string** |  | [optional] [default to undefined]
**error_type** | **string** |  | [optional] [default to undefined]
**session_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowInvokeResponse } from 'flowhunt';

const instance: FlowInvokeResponse = {
    outputs,
    credit_usage,
    ai_answer,
    credits,
    _final,
    status,
    error_message,
    error_type,
    session_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
