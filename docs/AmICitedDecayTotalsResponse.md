# AmICitedDecayTotalsResponse

The site\'s own click change, split the same way every row is.  ``demand + rate + new_clicks - lost_clicks + unattributed_clicks`` equals the site\'s click delta exactly, and ``position + ctr + unsplit_rate`` equals ``rate`` exactly. ``unsplit_rate`` is the rate effect of rows the curve could not split — a rank the fit never published, or a workspace with no fit at all, where it is the whole of ``rate``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**demand** | **number** |  | [default to undefined]
**rate** | **number** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**unsplit_rate** | **number** |  | [default to undefined]
**new_clicks** | **number** |  | [default to undefined]
**lost_clicks** | **number** |  | [default to undefined]
**unattributed_clicks** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedDecayTotalsResponse } from 'flowhunt';

const instance: AmICitedDecayTotalsResponse = {
    demand,
    rate,
    position,
    ctr,
    unsplit_rate,
    new_clicks,
    lost_clicks,
    unattributed_clicks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
