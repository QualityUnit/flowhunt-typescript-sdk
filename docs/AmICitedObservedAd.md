# AmICitedObservedAd

One sponsored placement as our scrapes observed it, and where.  The link back to the prompt is the point of this view, so ``prompt_id`` and ``prompt_content`` ride along. ``prompt_content`` is ``None`` when the prompt has since been deleted — the occurrence still happened, so the ad is kept and the UI simply drops the link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad** | [**AmICitedResponseAd**](AmICitedResponseAd.md) |  | [default to undefined]
**prompt_id** | **string** |  | [optional] [default to undefined]
**prompt_content** | **string** |  | [optional] [default to undefined]
**provider** | **string** |  | [optional] [default to undefined]
**seen_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedObservedAd } from 'flowhunt';

const instance: AmICitedObservedAd = {
    ad,
    prompt_id,
    prompt_content,
    provider,
    seen_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
