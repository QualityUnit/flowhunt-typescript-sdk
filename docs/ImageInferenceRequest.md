# ImageInferenceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**base_model** | [**BaseFoundationModel**](BaseFoundationModel.md) | The base model to use for inference | [default to undefined]
**prompt** | **string** | The prompt to use for inference | [default to undefined]
**number_of_outputs** | **number** | The number of outputs to generate | [optional] [default to 1]
**aspect_ratio** | [**AspecRatio**](AspecRatio.md) | The aspect ratio of the output images | [optional] [default to undefined]
**steps** | **number** |  | [optional] [default to undefined]
**guidance_scale** | **number** |  | [optional] [default to undefined]
**styles** | **Array&lt;string&gt;** | The list of styles to use in the inference process | [optional] [default to undefined]
**effects** | **Array&lt;string&gt;** | The list of effects to use in the inference process | [optional] [default to undefined]
**use_ai_agent** | **boolean** | Whether to use the AI agent in the inference process | [optional] [default to false]
**reference_images** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**reference_videos** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**duration** | **number** |  | [optional] [default to undefined]
**resolution** | **string** |  | [optional] [default to undefined]
**generate_audio** | **boolean** |  | [optional] [default to undefined]
**start_image** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**last_frame** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { ImageInferenceRequest } from 'flowhunt';

const instance: ImageInferenceRequest = {
    base_model,
    prompt,
    number_of_outputs,
    aspect_ratio,
    steps,
    guidance_scale,
    styles,
    effects,
    use_ai_agent,
    reference_images,
    reference_videos,
    duration,
    resolution,
    generate_audio,
    start_image,
    last_frame,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
