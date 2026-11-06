# CruxPromptRow

One cited URL\'s citation and CrUX performance data for a prompt heatmap row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [optional] [default to undefined]
**domain_name** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**providers** | **Array&lt;{ [key: string]: any; } | null&gt;** |  | [optional] [default to undefined]
**best_rank** | **number** |  | [optional] [default to undefined]
**citations** | **number** |  | [optional] [default to 0]
**coverage** | **string** |  | [default to undefined]
**score** | **number** |  | [optional] [default to undefined]
**core_web_vitals_pass** | **boolean** |  | [optional] [default to undefined]
**metrics** | [**CruxHomepageMetrics**](CruxHomepageMetrics.md) |  | [default to undefined]

## Example

```typescript
import { CruxPromptRow } from 'flowhunt';

const instance: CruxPromptRow = {
    url,
    domain_name,
    title,
    providers,
    best_rank,
    citations,
    coverage,
    score,
    core_web_vitals_pass,
    metrics,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
