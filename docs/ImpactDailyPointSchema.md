# ImpactDailyPointSchema

One measured UTC day, tagged by window and by which year it belongs to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**value** | **number** |  | [default to undefined]
**window** | [**ImpactWindowKind**](ImpactWindowKind.md) |  | [default to undefined]
**year_offset** | **number** |  | [default to undefined]

## Example

```typescript
import { ImpactDailyPointSchema } from 'flowhunt';

const instance: ImpactDailyPointSchema = {
    date,
    value,
    window,
    year_offset,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
