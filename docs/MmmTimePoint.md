# MmmTimePoint

Observed and posterior weekly outcome decomposition.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week_start** | **string** |  | [default to undefined]
**actual** | **number** |  | [default to undefined]
**expected** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**baseline** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**incremental** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**paid_incremental** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] [default to undefined]
**organic_incremental** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] [default to undefined]
**organic_activity** | **number** |  | [optional] [default to undefined]
**spend_micros** | **number** |  | [optional] [default to undefined]
**incremental_cost_per_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MmmTimePoint } from 'flowhunt';

const instance: MmmTimePoint = {
    week_start,
    actual,
    expected,
    baseline,
    incremental,
    paid_incremental,
    organic_incremental,
    organic_activity,
    spend_micros,
    incremental_cost_per_outcome,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
