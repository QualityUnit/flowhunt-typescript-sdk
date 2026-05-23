# ModelCapabilitiesResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**supports_loras** | **boolean** |  | [optional] [default to false]
**supports_guidance** | **boolean** |  | [optional] [default to false]
**supports_cfg** | **boolean** |  | [optional] [default to false]
**supports_steps** | **boolean** |  | [optional] [default to false]
**supports_multiple_outputs** | **boolean** |  | [optional] [default to false]
**supports_aspect_ratio** | **boolean** |  | [optional] [default to true]
**supports_characters** | **boolean** |  | [optional] [default to false]
**supports_resolution** | **boolean** |  | [optional] [default to false]
**supports_duration** | **boolean** |  | [optional] [default to false]
**supports_audio** | **boolean** |  | [optional] [default to false]
**supports_reference_images** | **boolean** |  | [optional] [default to false]
**supports_reference_videos** | **boolean** |  | [optional] [default to false]
**supports_start_image** | **boolean** |  | [optional] [default to false]
**supports_last_image** | **boolean** |  | [optional] [default to false]
**supports_prompt** | **boolean** |  | [optional] [default to true]
**supports_size** | **boolean** |  | [optional] [default to false]
**requires_reference_images** | **boolean** |  | [optional] [default to false]
**requires_reference_videos** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { ModelCapabilitiesResponse } from 'flowhunt';

const instance: ModelCapabilitiesResponse = {
    supports_loras,
    supports_guidance,
    supports_cfg,
    supports_steps,
    supports_multiple_outputs,
    supports_aspect_ratio,
    supports_characters,
    supports_resolution,
    supports_duration,
    supports_audio,
    supports_reference_images,
    supports_reference_videos,
    supports_start_image,
    supports_last_image,
    supports_prompt,
    supports_size,
    requires_reference_images,
    requires_reference_videos,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
