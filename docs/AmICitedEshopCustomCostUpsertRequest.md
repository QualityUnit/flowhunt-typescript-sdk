# AmICitedEshopCustomCostUpsertRequest

One cost no order line explains, and the period it is spread over.  Both ends are required, unlike the effective-dated tables: this answers \"spread this amount across these days\", and a range with no end has no day count to divide by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cost_id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**cost_type** | [**CustomCostType**](CustomCostType.md) |  | [default to undefined]
**recurrence** | [**CostRecurrence**](CostRecurrence.md) |  | [optional] [default to undefined]
**amount_micros** | **number** | Integer micros, so a cent survives the round trip | [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**effective_from** | **string** |  | [default to undefined]
**effective_to** | **string** |  | [default to undefined]
**channel_id** | **string** |  | [optional] [default to undefined]
**sub_label** | **string** |  | [optional] [default to undefined]
**delivery_from** | **string** |  | [optional] [default to undefined]
**delivery_to** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopCustomCostUpsertRequest } from 'flowhunt';

const instance: AmICitedEshopCustomCostUpsertRequest = {
    cost_id,
    name,
    cost_type,
    recurrence,
    amount_micros,
    currency_code,
    effective_from,
    effective_to,
    channel_id,
    sub_label,
    delivery_from,
    delivery_to,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
