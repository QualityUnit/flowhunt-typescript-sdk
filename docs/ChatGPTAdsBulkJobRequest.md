# ChatGPTAdsBulkJobRequest

A bulk mutation job. Always applied — there is no dry-run mode.  The API\'s `validate_only` is deliberately not exposed: it validates each operation\'s *shape*, not that the target exists (an operation aimed at a missing id still comes back `validated`, verified live), so it read as a safety gate it never was. Omitting the field commits the job, which is also verified live.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**operations** | [**Array&lt;ChatGPTAdsBulkOperation&gt;**](ChatGPTAdsBulkOperation.md) |  | [default to undefined]
**partial_failure** | **boolean** | Keep going after a failed operation, as the API defaults to. | [optional] [default to true]
**idempotency_key** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsBulkJobRequest } from 'flowhunt';

const instance: ChatGPTAdsBulkJobRequest = {
    operations,
    partial_failure,
    idempotency_key,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
