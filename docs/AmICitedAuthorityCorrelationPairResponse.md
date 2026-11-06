# AmICitedAuthorityCorrelationPairResponse

One matrix cell: two metrics and how they moved together.  Half the square, because a correlation matrix is symmetric and its diagonal is 1 by definition. `pairs` is per cell: two metrics can be known for different hosts, so one cell can be published while the one beside it is withheld for too small a sample.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_x** | **string** |  | [default to undefined]
**metric_y** | **string** |  | [default to undefined]
**coefficient** | **number** |  | [optional] [default to undefined]
**pairs** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedAuthorityCorrelationPairResponse } from 'flowhunt';

const instance: AmICitedAuthorityCorrelationPairResponse = {
    metric_x,
    metric_y,
    coefficient,
    pairs,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
