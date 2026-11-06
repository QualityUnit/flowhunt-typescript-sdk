# UptimeTransactionStepRequest

One ordered HTTP step in a transaction monitor request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**method** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**headers** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**body** | **string** |  | [optional] [default to undefined]
**extract** | [**Array&lt;UptimeTransactionExtractRequest&gt;**](UptimeTransactionExtractRequest.md) |  | [optional] [default to undefined]
**assert** | [**UptimeTransactionAssertRequest**](UptimeTransactionAssertRequest.md) |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeTransactionStepRequest } from 'flowhunt';

const instance: UptimeTransactionStepRequest = {
    name,
    method,
    url,
    headers,
    body,
    extract,
    assert,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
