# ChatGPTAdsBulkOperation

One operation in a bulk job.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operation_id** | **string** | Unique within the job; results are matched back by it. | [default to undefined]
**type** | **string** | One of the six documented bulk operation types. | [default to undefined]
**input** | **{ [key: string]: any; }** | The bulk API\&#39;s own field set for this type, which is not the single-resource one: a campaign\&#39;s budget is &#x60;max_budget_micros&#x60; and an ad group\&#39;s bid is a flat &#x60;max_bid_micros&#x60;. | [default to undefined]
**target_resource_id** | **string** |  | [optional] [default to undefined]
**idempotency_key** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsBulkOperation } from 'flowhunt';

const instance: ChatGPTAdsBulkOperation = {
    operation_id,
    type,
    input,
    target_resource_id,
    idempotency_key,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
