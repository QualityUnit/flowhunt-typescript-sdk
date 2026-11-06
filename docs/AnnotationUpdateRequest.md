# AnnotationUpdateRequest

Mutable annotation fields; producer identity is deliberately absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | [optional] [default to undefined]
**event_at** | **string** |  | [optional] [default to undefined]
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | [optional] [default to undefined]
**scope_value** | **string** |  | [optional] [default to undefined]
**production_cost_micros** | **number** |  | [optional] [default to undefined]
**cost_currency_code** | **string** |  | [optional] [default to undefined]
**expectations** | [**Array&lt;AnnotationExpectationUpsertRequest&gt;**](AnnotationExpectationUpsertRequest.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationUpdateRequest } from 'flowhunt';

const instance: AnnotationUpdateRequest = {
    title,
    note,
    category,
    event_at,
    scope_type,
    scope_value,
    production_cost_micros,
    cost_currency_code,
    expectations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
