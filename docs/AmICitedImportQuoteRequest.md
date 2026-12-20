# AmICitedImportQuoteRequest

The mapping to price, which does not have to exist yet.  Quoting takes the proposed property rather than reading a saved mapping because saving one is what starts the storage charges: the user sees the price while connecting is still only a proposal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integration_id** | **string** |  | [default to undefined]
**external_account_id** | **string** |  | [optional] [default to undefined]
**external_account_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**external_property** | **string** |  | [optional] [default to undefined]
**lookback_days** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedImportQuoteRequest } from 'flowhunt';

const instance: AmICitedImportQuoteRequest = {
    integration_id,
    external_account_id,
    external_account_ids,
    external_property,
    lookback_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
