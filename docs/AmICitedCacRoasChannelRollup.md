# AmICitedCacRoasChannelRollup

One reconciled channel aggregate across the requested range.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **string** |  | [default to undefined]
**model** | **string** |  | [default to undefined]
**lookback_days** | **number** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**cost_currency** | **string** |  | [default to undefined]
**attributed_conversions** | **number** |  | [default to undefined]
**attributed_value_micros** | **number** |  | [default to undefined]
**value_currency** | **string** |  | [default to undefined]
**cac_micros** | **number** |  | [default to undefined]
**cpa_micros** | **number** |  | [default to undefined]
**roas** | **number** |  | [default to undefined]
**unpriced_value_currencies** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCacRoasChannelRollup } from 'flowhunt';

const instance: AmICitedCacRoasChannelRollup = {
    channel,
    model,
    lookback_days,
    cost_micros,
    cost_currency,
    attributed_conversions,
    attributed_value_micros,
    value_currency,
    cac_micros,
    cpa_micros,
    roas,
    unpriced_value_currencies,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
