# LinkPlacementListResponse

One page of placements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placements** | [**Array&lt;LinkPlacementSchema&gt;**](LinkPlacementSchema.md) |  | [optional] [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**page** | **number** |  | [optional] [default to 1]
**page_size** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { LinkPlacementListResponse } from 'flowhunt';

const instance: LinkPlacementListResponse = {
    placements,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
