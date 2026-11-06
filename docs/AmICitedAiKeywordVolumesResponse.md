# AmICitedAiKeywordVolumesResponse

Snapshot of one queued AI search-volume request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**request_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**keywords** | [**Array&lt;AmICitedAiKeywordVolumeResponse&gt;**](AmICitedAiKeywordVolumeResponse.md) |  | [optional] [default to undefined]
**count** | **number** |  | [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAiKeywordVolumesResponse } from 'flowhunt';

const instance: AmICitedAiKeywordVolumesResponse = {
    request_id,
    status,
    keywords,
    count,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
