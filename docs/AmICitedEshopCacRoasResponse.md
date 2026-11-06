# AmICitedEshopCacRoasResponse

Measured performance with explicit attribution and platform scope.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_days** | [**Array&lt;AmICitedCacRoasRow&gt;**](AmICitedCacRoasRow.md) |  | [default to undefined]
**channel_rollups** | [**Array&lt;AmICitedCacRoasChannelRollup&gt;**](AmICitedCacRoasChannelRollup.md) |  | [default to undefined]
**model** | **string** |  | [default to undefined]
**lookback_days** | **number** |  | [default to undefined]
**platforms_included** | **Array&lt;string&gt;** |  | [default to undefined]
**reporting_currency** | **string** |  | [default to undefined]
**diagnostics** | **{ [key: string]: number; }** |  | [default to undefined]
**revenue_basis** | **string** |  | [default to undefined]
**available_bases** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCacRoasResponse } from 'flowhunt';

const instance: AmICitedEshopCacRoasResponse = {
    campaign_days,
    channel_rollups,
    model,
    lookback_days,
    platforms_included,
    reporting_currency,
    diagnostics,
    revenue_basis,
    available_bases,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
