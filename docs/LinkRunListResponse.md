# LinkRunListResponse

One page of a domain\'s apply/removal/generate runs, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runs** | [**Array&lt;LinkRunSchema&gt;**](LinkRunSchema.md) |  | [optional] [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**page** | **number** |  | [optional] [default to 1]
**page_size** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { LinkRunListResponse } from 'flowhunt';

const instance: LinkRunListResponse = {
    runs,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
