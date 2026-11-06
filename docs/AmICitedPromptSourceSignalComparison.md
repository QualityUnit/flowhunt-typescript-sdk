# AmICitedPromptSourceSignalComparison

Best-effort cached page signals for the prompt\'s cited URLs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**Array&lt;AmICitedPromptSourceSignalSource&gt;**](AmICitedPromptSourceSignalSource.md) |  | [default to undefined]
**rows** | [**Array&lt;AmICitedPromptSourceSignalRow&gt;**](AmICitedPromptSourceSignalRow.md) |  | [default to undefined]
**coverage** | [**AmICitedPromptSourceSignalCoverage**](AmICitedPromptSourceSignalCoverage.md) |  | [default to undefined]
**unmeasured** | [**Array&lt;AmICitedPromptSourceUnmeasured&gt;**](AmICitedPromptSourceUnmeasured.md) |  | [optional] [default to undefined]
**unavailable** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptSourceSignalComparison } from 'flowhunt';

const instance: AmICitedPromptSourceSignalComparison = {
    sources,
    rows,
    coverage,
    unmeasured,
    unavailable,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
