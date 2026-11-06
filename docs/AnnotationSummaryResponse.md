# AnnotationSummaryResponse

Management-list annotation row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**note** | **string** |  | [default to undefined]
**category** | [**AnnotationCategory**](AnnotationCategory.md) |  | [default to undefined]
**source_key** | **string** |  | [optional] [default to undefined]
**event_at** | **string** |  | [default to undefined]
**scope_type** | [**AnnotationScopeType**](AnnotationScopeType.md) |  | [default to undefined]
**scope_value** | **string** |  | [default to undefined]
**production_cost_micros** | **number** |  | [optional] [default to undefined]
**cost_currency_code** | **string** |  | [optional] [default to undefined]
**created_by_user_id** | **string** |  | [optional] [default to undefined]
**created_by_name** | **string** |  | [optional] [default to undefined]
**closed_at** | **string** |  | [optional] [default to undefined]
**closed_verdict** | [**AnnotationClosureVerdict**](AnnotationClosureVerdict.md) |  | [optional] [default to undefined]
**closed_reason** | **string** |  | [optional] [default to undefined]
**closed_by_name** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**deleted_at** | **string** |  | [optional] [default to undefined]
**outcome** | [**AnnotationOutcome**](AnnotationOutcome.md) |  | [default to undefined]
**next_evaluate_on** | **string** |  | [optional] [default to undefined]
**checkpoint_count** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AnnotationSummaryResponse } from 'flowhunt';

const instance: AnnotationSummaryResponse = {
    annotation_id,
    title,
    note,
    category,
    source_key,
    event_at,
    scope_type,
    scope_value,
    production_cost_micros,
    cost_currency_code,
    created_by_user_id,
    created_by_name,
    closed_at,
    closed_verdict,
    closed_reason,
    closed_by_name,
    created_at,
    updated_at,
    deleted_at,
    outcome,
    next_evaluate_on,
    checkpoint_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
