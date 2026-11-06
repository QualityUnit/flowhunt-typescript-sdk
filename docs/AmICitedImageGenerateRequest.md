# AmICitedImageGenerateRequest

Prompt and options for one Photomatic AI image generation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | **string** | What the image should show, e.g. a blog cover | [default to undefined]
**aspect_ratio** | **string** | Aspect ratio of the images | [optional] [default to AspectRatioEnum__169]
**count** | **number** | How many images to generate | [optional] [default to 1]
**model** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedImageGenerateRequest } from 'flowhunt';

const instance: AmICitedImageGenerateRequest = {
    prompt,
    aspect_ratio,
    count,
    model,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
