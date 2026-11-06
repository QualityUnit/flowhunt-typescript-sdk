# AmICitedDecayConfidenceResponse

How far to trust one row\'s decomposition.  ``fallback_level`` is the rung of the curve\'s fallback ladder the expectation came from: a row measured against its own directory\'s curve and one measured against the whole site\'s look identical once rendered and are not equally trustworthy. Null when no curve covered the row\'s rank.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**min_period_clicks** | **number** |  | [default to undefined]
**fallback_level** | [**CtrCurveLevel**](CtrCurveLevel.md) |  | [optional] [default to undefined]
**sample_impressions** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedDecayConfidenceResponse } from 'flowhunt';

const instance: AmICitedDecayConfidenceResponse = {
    min_period_clicks,
    fallback_level,
    sample_impressions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
