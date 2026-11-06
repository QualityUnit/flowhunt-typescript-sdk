# UptimeTransactionAssertRequest

Assertions attached to a transaction step request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_codes** | **string** |  | [optional] [default to '2xx']
**keyword** | **string** |  | [optional] [default to undefined]
**keyword_must_be_absent** | **boolean** |  | [optional] [default to false]
**max_response_ms** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeTransactionAssertRequest } from 'flowhunt';

const instance: UptimeTransactionAssertRequest = {
    status_codes,
    keyword,
    keyword_must_be_absent,
    max_response_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
