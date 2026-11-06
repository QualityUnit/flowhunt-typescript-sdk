# AmICitedFanOutHistoryGroup

Sub-queries an engine phrased around one shared search term.  A fan-out is a few themes rephrased several ways, so the panel reads as a content brief rather than forty near-duplicate rows. ``term`` is the longest n-gram the group shares; ``None`` marks the remainder that shares nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **string** |  | [optional] [default to undefined]
**query_count** | **number** |  | [default to undefined]
**queries** | [**Array&lt;AmICitedFanOutHistoryQueryItem&gt;**](AmICitedFanOutHistoryQueryItem.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedFanOutHistoryGroup } from 'flowhunt';

const instance: AmICitedFanOutHistoryGroup = {
    term,
    query_count,
    queries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
