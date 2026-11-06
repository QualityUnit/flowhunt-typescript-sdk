# WindowMeasurementSchema

One window\'s own comparable figure: a per-day mean, plus its evidence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window** | [**ImpactDateWindowSchema**](ImpactDateWindowSchema.md) |  | [default to undefined]
**status** | [**WindowStatus**](WindowStatus.md) |  | [default to undefined]
**valid_days** | **number** |  | [default to undefined]
**total_days** | **number** |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**per_day_value** | **number** |  | [default to undefined]

## Example

```typescript
import { WindowMeasurementSchema } from 'flowhunt';

const instance: WindowMeasurementSchema = {
    window,
    status,
    valid_days,
    total_days,
    total,
    per_day_value,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
