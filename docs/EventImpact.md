# EventImpact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**event_at** | **string** |  | [default to undefined]
**scope_type** | **string** |  | [default to undefined]
**scope_value** | **string** |  | [default to undefined]
**before** | [**EventWindow**](EventWindow.md) |  | [default to undefined]
**after** | [**EventWindow**](EventWindow.md) |  | [default to undefined]
**control_before** | [**EventWindow**](EventWindow.md) |  | [default to undefined]
**control_after** | [**EventWindow**](EventWindow.md) |  | [default to undefined]
**click_change** | **number** |  | [optional] [default to undefined]
**adjusted_click_change** | **number** |  | [optional] [default to undefined]
**complete** | **boolean** |  | [default to undefined]

## Example

```typescript
import { EventImpact } from 'flowhunt';

const instance: EventImpact = {
    annotation_id,
    title,
    category,
    event_at,
    scope_type,
    scope_value,
    before,
    after,
    control_before,
    control_after,
    click_change,
    adjusted_click_change,
    complete,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
