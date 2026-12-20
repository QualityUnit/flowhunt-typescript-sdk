# BrokenPagesResponse

The stored erroring pages of a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** |  | [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**total** | **number** | Erroring pages the vendor knows of | [optional] [default to 0]
**pages** | [**Array&lt;BrokenPageSchema&gt;**](BrokenPageSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { BrokenPagesResponse } from 'flowhunt';

const instance: BrokenPagesResponse = {
    state,
    fetched_at,
    total,
    pages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
