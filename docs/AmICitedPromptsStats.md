# AmICitedPromptsStats

Aggregate summary stats across all tracked prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracked** | **number** |  | [default to undefined]
**cited** | **number** |  | [default to undefined]
**missing** | **number** |  | [default to undefined]
**avg_rank** | **number** |  | [optional] [default to undefined]
**total_runs** | **number** |  | [default to undefined]
**engines** | **number** |  | [default to undefined]
**daily_tracked** | **number** |  | [optional] [default to 0]
**brand_mentions** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AmICitedPromptsStats } from 'flowhunt';

const instance: AmICitedPromptsStats = {
    tracked,
    cited,
    missing,
    avg_rank,
    total_runs,
    engines,
    daily_tracked,
    brand_mentions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
