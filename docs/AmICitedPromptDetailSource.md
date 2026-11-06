# AmICitedPromptDetailSource

A cited source URL for one engine, aggregated per unique URL across every run in the filter window (issue #6675).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [optional] [default to undefined]
**host** | **string** |  | [optional] [default to undefined]
**path** | **string** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**citations** | **number** |  | [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**freshness** | [**AmICitedSourceFreshness**](AmICitedSourceFreshness.md) |  | [optional] [default to undefined]
**page_type** | **string** |  | [optional] [default to undefined]
**content_format** | **string** |  | [optional] [default to undefined]
**content_angle** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptDetailSource } from 'flowhunt';

const instance: AmICitedPromptDetailSource = {
    url,
    host,
    path,
    avg_position,
    citations,
    is_you,
    freshness,
    page_type,
    content_format,
    content_angle,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
