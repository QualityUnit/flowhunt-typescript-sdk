# VimeoUploadResponse

Result of uploading a generated video to Vimeo.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**video_uri** | **string** |  | [optional] [default to undefined]
**size** | **number** | Number of bytes uploaded to Vimeo | [default to undefined]
**complete** | **boolean** | Whether all bytes were transferred to Vimeo | [default to undefined]

## Example

```typescript
import { VimeoUploadResponse } from 'flowhunt';

const instance: VimeoUploadResponse = {
    video_uri,
    size,
    complete,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
