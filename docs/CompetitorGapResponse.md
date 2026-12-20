# CompetitorGapResponse

The stored competitor gap of a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** |  | [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**competitors** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**rows** | [**Array&lt;CompetitorGapRowSchema&gt;**](CompetitorGapRowSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorGapResponse } from 'flowhunt';

const instance: CompetitorGapResponse = {
    state,
    fetched_at,
    competitors,
    rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
