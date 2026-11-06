# AmICitedBrandVisibilityRunResponse

A free Brand Visibility report — the same shape while running and done.  The initiate endpoint returns it in ``pending`` with every provider row parked, and the poll endpoint returns the same document as it fills in, so the client renders one view from one schema throughout.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**website** | **string** |  | [default to undefined]
**brand_name** | **string** |  | [default to undefined]
**domain** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**providers** | [**Array&lt;ProviderVisibilitySchema&gt;**](ProviderVisibilitySchema.md) |  | [default to undefined]
**competitive_landscape** | [**Array&lt;CompetitorMentionSchema&gt;**](CompetitorMentionSchema.md) |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedBrandVisibilityRunResponse } from 'flowhunt';

const instance: AmICitedBrandVisibilityRunResponse = {
    run_id,
    workspace_id,
    website,
    brand_name,
    domain,
    status,
    providers,
    competitive_landscape,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
