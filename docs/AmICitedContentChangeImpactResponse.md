# AmICitedContentChangeImpactResponse

How one change type\'s measurable changes moved, before against after.  ``measured`` counts the edits whose two windows were both measured. A published page has no before window, so its half carries only after-side totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**change_type** | **string** |  | [default to undefined]
**measured** | **number** |  | [optional] [default to 0]
**clicks_gained** | **number** |  | [optional] [default to 0]
**clicks_lost** | **number** |  | [optional] [default to 0]
**impressions_gained** | **number** |  | [optional] [default to 0]
**impressions_lost** | **number** |  | [optional] [default to 0]
**position_improved** | **number** |  | [optional] [default to 0]
**position_worsened** | **number** |  | [optional] [default to 0]
**before_clicks** | **number** |  | [optional] [default to 0]
**after_clicks** | **number** |  | [optional] [default to 0]
**before_impressions** | **number** |  | [optional] [default to 0]
**after_impressions** | **number** |  | [optional] [default to 0]
**before_position** | **number** |  | [optional] [default to undefined]
**after_position** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedContentChangeImpactResponse } from 'flowhunt';

const instance: AmICitedContentChangeImpactResponse = {
    change_type,
    measured,
    clicks_gained,
    clicks_lost,
    impressions_gained,
    impressions_lost,
    position_improved,
    position_worsened,
    before_clicks,
    after_clicks,
    before_impressions,
    after_impressions,
    before_position,
    after_position,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
