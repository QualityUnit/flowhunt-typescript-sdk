# AmICitedContentChangeAgeBandResponse

Changes grouped by how long ago they happened.  Every band is present even when empty, so the axis is the same shape on every domain and two reads can be compared by eye.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | **string** |  | [default to undefined]
**change_type** | **string** |  | [default to undefined]
**changes** | **number** |  | [default to undefined]
**hits** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**position** | **number** |  | [optional] [default to undefined]
**median_days_to_first_click** | **number** |  | [optional] [default to undefined]
**median_days_impression_to_click** | **number** |  | [optional] [default to undefined]
**median_days_to_first_impression** | **number** |  | [optional] [default to undefined]
**indexing_sample** | **number** |  | [optional] [default to 0]
**indexing_shown** | **number** |  | [optional] [default to 0]
**median_days_to_first_impression_all** | **number** |  | [optional] [default to undefined]
**indexing_sample_all** | **number** |  | [optional] [default to 0]
**indexing_shown_all** | **number** |  | [optional] [default to 0]
**median_days_waiting** | **number** |  | [optional] [default to undefined]
**median_days_waiting_all** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedContentChangeAgeBandResponse } from 'flowhunt';

const instance: AmICitedContentChangeAgeBandResponse = {
    band,
    change_type,
    changes,
    hits,
    clicks,
    impressions,
    position,
    median_days_to_first_click,
    median_days_impression_to_click,
    median_days_to_first_impression,
    indexing_sample,
    indexing_shown,
    median_days_to_first_impression_all,
    indexing_sample_all,
    indexing_shown_all,
    median_days_waiting,
    median_days_waiting_all,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
