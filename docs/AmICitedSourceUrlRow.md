# AmICitedSourceUrlRow

One URL\'s row in the sources metrics table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**path** | **string** |  | [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**host** | **string** |  | [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**source_type** | [**SourceType**](SourceType.md) |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**share** | **number** |  | [default to undefined]
**delta** | **number** |  | [optional] [default to undefined]
**prev_citations** | **number** |  | [optional] [default to undefined]
**engines** | [**Array&lt;AmICitedPromptEngine&gt;**](AmICitedPromptEngine.md) |  | [default to undefined]
**by_provider** | **{ [key: string]: number; }** |  | [default to undefined]
**last** | **string** |  | [optional] [default to undefined]
**trend** | **Array&lt;number&gt;** |  | [default to undefined]
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] [default to undefined]
**freshness** | [**AmICitedSourceFreshness**](AmICitedSourceFreshness.md) |  | [optional] [default to undefined]
**page_type** | **string** |  | [optional] [default to undefined]
**content_format** | **string** |  | [optional] [default to undefined]
**content_angle** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSourceUrlRow } from 'flowhunt';

const instance: AmICitedSourceUrlRow = {
    url,
    path,
    title,
    host,
    is_you,
    source_type,
    citations,
    share,
    delta,
    prev_citations,
    engines,
    by_provider,
    last,
    trend,
    web_vitals,
    freshness,
    page_type,
    content_format,
    content_angle,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
