# AmICitedObservedAdsResponse

Every sponsored placement seen across a domain\'s prompts, newest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**totals** | [**AmICitedObservedAdsTotals**](AmICitedObservedAdsTotals.md) |  | [default to undefined]
**ads** | [**Array&lt;AmICitedObservedAd&gt;**](AmICitedObservedAd.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedObservedAdsResponse } from 'flowhunt';

const instance: AmICitedObservedAdsResponse = {
    workspace_id,
    domain_id,
    range,
    totals,
    ads,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
