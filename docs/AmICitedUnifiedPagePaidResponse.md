# AmICitedUnifiedPagePaidResponse

One ads network\'s measured page contribution with per-currency spend.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**spend** | [**Array&lt;AmICitedUnifiedPageMoneyResponse&gt;**](AmICitedUnifiedPageMoneyResponse.md) |  | [optional] [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**average_cpc_micros** | **number** |  | [optional] [default to undefined]
**ad_groups** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedUnifiedPagePaidResponse } from 'flowhunt';

const instance: AmICitedUnifiedPagePaidResponse = {
    platform,
    spend,
    clicks,
    impressions,
    conversions,
    average_cpc_micros,
    ad_groups,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
