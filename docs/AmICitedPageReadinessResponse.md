# AmICitedPageReadinessResponse

Which AI-readiness readings already exist for this row\'s page.  A reference, never a recomputation. An empty ``panels`` means nothing has been collected for the page yet, which is itself the actionable state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  | [optional] [default to undefined]
**panels** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPageReadinessResponse } from 'flowhunt';

const instance: AmICitedPageReadinessResponse = {
    page,
    panels,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
