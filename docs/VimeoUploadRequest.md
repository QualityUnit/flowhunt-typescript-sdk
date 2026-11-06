# VimeoUploadRequest

Request to upload a generated video to Vimeo.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**video_url** | **string** | URL of the generated video to upload to Vimeo (delivery or HTTP URL) | [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**privacy_view** | **string** |  | [optional] [default to undefined]
**folder_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { VimeoUploadRequest } from 'flowhunt';

const instance: VimeoUploadRequest = {
    video_url,
    name,
    description,
    privacy_view,
    folder_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
