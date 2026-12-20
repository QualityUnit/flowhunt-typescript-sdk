# PlannerStatus

Whether a domain can use Keyword Planner, with locally tracked usage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [default to undefined]
**state** | [**PlannerConnectionState**](PlannerConnectionState.md) |  | [default to undefined]
**customer_id** | **string** |  | [optional] [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**usage** | [**PlannerUsage**](PlannerUsage.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PlannerStatus } from 'flowhunt';

const instance: PlannerStatus = {
    domain_id,
    state,
    customer_id,
    currency_code,
    usage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
