# ProfitTrueDayResponse

Report one day\'s spend returns against revenue, CM2, and CM3.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**meta_observed** | **boolean** |  | [default to undefined]
**meta_spend_micros** | **number** |  | [default to undefined]
**realized_net_revenue_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**cm3_micros** | **number** |  | [default to undefined]
**revenue_roas** | **number** |  | [default to undefined]
**cm2_roas** | **number** |  | [default to undefined]
**cm3_roas** | **number** |  | [default to undefined]
**contribution_unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { ProfitTrueDayResponse } from 'flowhunt';

const instance: ProfitTrueDayResponse = {
    date,
    meta_observed,
    meta_spend_micros,
    realized_net_revenue_micros,
    cm2_micros,
    cm3_micros,
    revenue_roas,
    cm2_roas,
    cm3_roas,
    contribution_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
