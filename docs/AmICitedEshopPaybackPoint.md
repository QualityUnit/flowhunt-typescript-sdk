# AmICitedEshopPaybackPoint

What the average day is worth once it is this many days old.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**age_days** | **number** |  | [default to undefined]
**average_profit_micros** | **number** |  | [default to undefined]
**green_share** | **number** | Share of the days tracked at this age already in the black, 0 to 1. | [default to undefined]
**days_tracked** | **number** | How many days were old enough to be averaged here. Later ages have fewer. | [default to undefined]

## Example

```typescript
import { AmICitedEshopPaybackPoint } from 'flowhunt';

const instance: AmICitedEshopPaybackPoint = {
    age_days,
    average_profit_micros,
    green_share,
    days_tracked,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
