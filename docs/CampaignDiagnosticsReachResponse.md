# CampaignDiagnosticsReachResponse

The reach cohort: its window, medians and whether quadrants apply.  Reach is stored for 7, 30 and 90-day windows only; a selected window of another length has ``window_days`` null and no reach for any campaign.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **number** |  | [default to undefined]
**supported_window_days** | **Array&lt;number&gt;** |  | [default to undefined]
**median_cpmr_micros** | **number** |  | [default to undefined]
**median_cpa_micros** | **number** |  | [default to undefined]
**split_cpa_micros** | **number** |  | [default to undefined]
**cohort_size** | **number** |  | [default to undefined]
**quadrants_available** | **boolean** |  | [default to undefined]

## Example

```typescript
import { CampaignDiagnosticsReachResponse } from 'flowhunt';

const instance: CampaignDiagnosticsReachResponse = {
    window_days,
    supported_window_days,
    median_cpmr_micros,
    median_cpa_micros,
    split_cpa_micros,
    cohort_size,
    quadrants_available,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
