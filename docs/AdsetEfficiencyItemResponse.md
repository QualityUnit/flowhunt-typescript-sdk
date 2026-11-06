# AdsetEfficiencyItemResponse

Pair one ad set\'s Meta delivery with shop-realized order efficiency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**adset_id** | **string** |  | [default to undefined]
**adset_name** | **string** |  | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**reach** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**link_clicks** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**cpc_micros** | **number** |  | [default to undefined]
**frequency** | **number** |  | [default to undefined]
**meta_conversions** | **number** |  | [default to undefined]
**realized_orders_in_window** | **number** |  | [default to undefined]
**cost_per_realized_order_micros** | **number** |  | [default to undefined]
**cost_per_realized_order_unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { AdsetEfficiencyItemResponse } from 'flowhunt';

const instance: AdsetEfficiencyItemResponse = {
    adset_id,
    adset_name,
    spend_micros,
    impressions,
    reach,
    clicks,
    link_clicks,
    ctr,
    cpc_micros,
    frequency,
    meta_conversions,
    realized_orders_in_window,
    cost_per_realized_order_micros,
    cost_per_realized_order_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
