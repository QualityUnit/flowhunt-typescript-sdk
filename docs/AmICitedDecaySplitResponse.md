# AmICitedDecaySplitResponse

One half of the site\'s change, decomposed on its own.  Losses and gains are reported apart because netting them hides both: a site that is flat overall while 40,000 position-driven losses cancel 40,000 demand-driven gains is not a flat site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delta_clicks** | **number** |  | [default to undefined]
**demand** | **number** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**unsplit_rate** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedDecaySplitResponse } from 'flowhunt';

const instance: AmICitedDecaySplitResponse = {
    delta_clicks,
    demand,
    position,
    ctr,
    unsplit_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
