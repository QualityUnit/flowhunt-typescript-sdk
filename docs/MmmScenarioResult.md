# MmmScenarioResult

Paired-draw outcome comparison for a budget scenario.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**method** | **string** |  | [optional] [default to 'posterior_draw_response_grid_interpolation']
**baseline_spend_micros** | **number** |  | [default to undefined]
**scenario_spend_micros** | **number** |  | [default to undefined]
**baseline_incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**scenario_incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**change** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**channel_outcomes** | [**{ [key: string]: CredibleInterval; }**](CredibleInterval.md) |  | [default to undefined]
**platform_outcomes** | [**{ [key: string]: CredibleInterval; }**](CredibleInterval.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MmmScenarioResult } from 'flowhunt';

const instance: MmmScenarioResult = {
    method,
    baseline_spend_micros,
    scenario_spend_micros,
    baseline_incremental_outcome,
    scenario_incremental_outcome,
    change,
    channel_outcomes,
    platform_outcomes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
