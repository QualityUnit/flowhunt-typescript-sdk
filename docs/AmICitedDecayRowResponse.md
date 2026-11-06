# AmICitedDecayRowResponse

One page, query or directory\'s click change and what caused it.  ``demand_clicks + rate_clicks`` equals ``delta_clicks`` exactly, and ``position_clicks + ctr_clicks`` equals ``rate_clicks`` wherever the site\'s own curve covered both of the row\'s ranks. All four are null on a ``new`` or ``lost`` row: position is undefined without impressions, so there is no expectation on the missing side to subtract.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **string** |  | [default to undefined]
**verdict** | [**DecayVerdict**](DecayVerdict.md) |  | [default to undefined]
**current_clicks** | **number** |  | [default to undefined]
**prior_clicks** | **number** |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]
**current_impressions** | **number** |  | [default to undefined]
**prior_impressions** | **number** |  | [default to undefined]
**current_position** | **number** |  | [optional] [default to undefined]
**prior_position** | **number** |  | [optional] [default to undefined]
**current_ctr** | **number** |  | [optional] [default to undefined]
**prior_ctr** | **number** |  | [optional] [default to undefined]
**current_expected_ctr** | **number** |  | [optional] [default to undefined]
**prior_expected_ctr** | **number** |  | [optional] [default to undefined]
**demand_clicks** | **number** |  | [optional] [default to undefined]
**rate_clicks** | **number** |  | [optional] [default to undefined]
**position_clicks** | **number** |  | [optional] [default to undefined]
**ctr_clicks** | **number** |  | [optional] [default to undefined]
**beyond_curve** | **boolean** |  | [optional] [default to false]
**confidence** | [**AmICitedDecayConfidenceResponse**](AmICitedDecayConfidenceResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedDecayRowResponse } from 'flowhunt';

const instance: AmICitedDecayRowResponse = {
    dimension,
    verdict,
    current_clicks,
    prior_clicks,
    delta_clicks,
    current_impressions,
    prior_impressions,
    current_position,
    prior_position,
    current_ctr,
    prior_ctr,
    current_expected_ctr,
    prior_expected_ctr,
    demand_clicks,
    rate_clicks,
    position_clicks,
    ctr_clicks,
    beyond_curve,
    confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
