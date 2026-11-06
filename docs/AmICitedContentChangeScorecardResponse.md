# AmICitedContentChangeScorecardResponse

How one half of the content programme did.  ``hits`` and ``hit_rate`` are taken over *settled* changes only, so a change too young to judge is neither a hit nor a miss and the rate cannot exceed one. ``changes - settled_changes`` is how much of the programme is pending.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**changes** | **number** |  | [default to undefined]
**settled_changes** | **number** |  | [default to undefined]
**hits** | **number** |  | [default to undefined]
**hit_rate** | **number** |  | [optional] [default to undefined]
**pages_with_impressions** | **number** |  | [optional] [default to 0]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**position** | **number** |  | [optional] [default to undefined]
**site_clicks** | **number** |  | [optional] [default to 0]
**share_of_site_clicks** | **number** |  | [optional] [default to undefined]
**median_days_to_first_click** | **number** |  | [optional] [default to undefined]
**median_days_impression_to_click** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedContentChangeScorecardResponse } from 'flowhunt';

const instance: AmICitedContentChangeScorecardResponse = {
    changes,
    settled_changes,
    hits,
    hit_rate,
    pages_with_impressions,
    clicks,
    impressions,
    position,
    site_clicks,
    share_of_site_clicks,
    median_days_to_first_click,
    median_days_impression_to_click,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
