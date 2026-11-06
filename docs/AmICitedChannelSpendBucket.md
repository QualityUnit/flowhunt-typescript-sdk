# AmICitedChannelSpendBucket

Money and clicks under one month (``YYYY-MM``) or one detail.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** |  | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**clicks** | **number** | From imported rows only; invoices have none | [default to undefined]

## Example

```typescript
import { AmICitedChannelSpendBucket } from 'flowhunt';

const instance: AmICitedChannelSpendBucket = {
    key,
    spend_micros,
    clicks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
