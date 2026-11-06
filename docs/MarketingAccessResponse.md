# MarketingAccessResponse

Whether the caller may read the Email Marketing console, and whether they may send.  Carries the merge-variable catalogue too: the console needs both the moment it mounts, and shipping them together keeps the UI from hard-coding a list that would silently drift from the backend\'s.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**allowed** | **boolean** |  | [optional] [default to false]
**can_send** | **boolean** |  | [optional] [default to false]
**variables** | [**Array&lt;MarketingVariableResponse&gt;**](MarketingVariableResponse.md) |  | [optional] [default to undefined]
**products** | [**Array&lt;ProductBrandingResponse&gt;**](ProductBrandingResponse.md) |  | [optional] [default to undefined]
**blocks** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { MarketingAccessResponse } from 'flowhunt';

const instance: MarketingAccessResponse = {
    allowed,
    can_send,
    variables,
    products,
    blocks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
