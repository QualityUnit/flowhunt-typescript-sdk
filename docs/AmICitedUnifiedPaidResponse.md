# AmICitedUnifiedPaidResponse

One ads network\'s paid-keyword contribution, in one currency.  One entry per currency and never summed across them, so a workspace running two account currencies shows two lines rather than a total in neither.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**conversions_value** | **number** |  | [default to undefined]
**average_cpc_micros** | **number** |  | [default to undefined]
**impression_share** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedUnifiedPaidResponse } from 'flowhunt';

const instance: AmICitedUnifiedPaidResponse = {
    platform,
    currency_code,
    impressions,
    clicks,
    cost_micros,
    conversions,
    conversions_value,
    average_cpc_micros,
    impression_share,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
