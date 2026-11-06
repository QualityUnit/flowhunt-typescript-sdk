# AmICitedContentChangeRowResponse

One URL we published or edited, and what it earned since.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  | [default to undefined]
**page_dirpath** | **string** |  | [default to undefined]
**change_type** | **string** |  | [default to undefined]
**changed_on** | **string** |  | [default to undefined]
**change_source** | **string** |  | [default to undefined]
**age_days** | **number** |  | [default to undefined]
**verdict** | **string** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**position** | **number** |  | [optional] [default to undefined]
**recent_clicks** | **number** |  | [optional] [default to 0]
**previous_clicks** | **number** |  | [optional] [default to 0]
**clicks_change** | **number** |  | [optional] [default to undefined]
**first_impression_date** | **string** |  | [optional] [default to undefined]
**first_click_date** | **string** |  | [optional] [default to undefined]
**days_to_first_click** | **number** |  | [optional] [default to undefined]
**days_impression_to_click** | **number** |  | [optional] [default to undefined]
**restamped** | **boolean** |  | [optional] [default to false]
**change_dates** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**before_clicks** | **number** |  | [optional] [default to undefined]
**after_clicks** | **number** |  | [optional] [default to undefined]
**before_impressions** | **number** |  | [optional] [default to undefined]
**after_impressions** | **number** |  | [optional] [default to undefined]
**before_position** | **number** |  | [optional] [default to undefined]
**after_position** | **number** |  | [optional] [default to undefined]
**clicks_delta** | **number** |  | [optional] [default to undefined]
**impressions_delta** | **number** |  | [optional] [default to undefined]
**weekly** | [**Array&lt;AmICitedContentChangeWeekResponse&gt;**](AmICitedContentChangeWeekResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedContentChangeRowResponse } from 'flowhunt';

const instance: AmICitedContentChangeRowResponse = {
    page,
    page_dirpath,
    change_type,
    changed_on,
    change_source,
    age_days,
    verdict,
    clicks,
    impressions,
    position,
    recent_clicks,
    previous_clicks,
    clicks_change,
    first_impression_date,
    first_click_date,
    days_to_first_click,
    days_impression_to_click,
    restamped,
    change_dates,
    before_clicks,
    after_clicks,
    before_impressions,
    after_impressions,
    before_position,
    after_position,
    clicks_delta,
    impressions_delta,
    weekly,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
