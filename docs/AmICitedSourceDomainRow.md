# AmICitedSourceDomainRow

One domain\'s row in the sources metrics table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**source_type** | [**SourceType**](SourceType.md) |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**urls** | **number** |  | [default to undefined]
**share** | **number** |  | [default to undefined]
**delta** | **number** |  | [optional] [default to undefined]
**prev_citations** | **number** |  | [optional] [default to undefined]
**engines** | [**Array&lt;AmICitedPromptEngine&gt;**](AmICitedPromptEngine.md) |  | [default to undefined]
**by_provider** | **{ [key: string]: number; }** |  | [default to undefined]
**trend** | **Array&lt;number&gt;** |  | [default to undefined]
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSourceDomainRow } from 'flowhunt';

const instance: AmICitedSourceDomainRow = {
    host,
    is_you,
    source_type,
    citations,
    urls,
    share,
    delta,
    prev_citations,
    engines,
    by_provider,
    trend,
    web_vitals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
