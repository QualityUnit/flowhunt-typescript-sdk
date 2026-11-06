# MmmConversionGoal

Which conversion or event a model counts, and what one is worth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **string** |  | [default to undefined]
**conversion_rule_id** | **string** |  | [optional] [default to undefined]
**event_name** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [default to undefined]
**count_unit** | **string** |  | [optional] [default to CountUnitEnum_Events]
**value** | **string** |  | [optional] [default to ValueEnum_None]
**value_per_conversion_micros** | **number** |  | [optional] [default to undefined]
**rule_fingerprint** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmConversionGoal } from 'flowhunt';

const instance: MmmConversionGoal = {
    source,
    conversion_rule_id,
    event_name,
    name,
    count_unit,
    value,
    value_per_conversion_micros,
    rule_fingerprint,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
