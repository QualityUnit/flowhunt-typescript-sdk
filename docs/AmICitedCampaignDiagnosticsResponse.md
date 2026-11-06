# AmICitedCampaignDiagnosticsResponse

The diagnostics for one comparable cohort of campaigns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**metric** | **string** |  | [default to undefined]
**ad_platform** | **string** |  | [default to undefined]
**available_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**capabilities** | [**Array&lt;CampaignDiagnosticsCapabilityResponse&gt;**](CampaignDiagnosticsCapabilityResponse.md) |  | [default to undefined]
**target_cpa_micros** | **number** |  | [default to undefined]
**target_source** | **string** |  | [default to undefined]
**method** | [**CampaignDiagnosticsMethodResponse**](CampaignDiagnosticsMethodResponse.md) |  | [default to undefined]
**window_includes_recent_days** | **boolean** |  | [default to undefined]
**counts** | [**CampaignDiagnosticsCountsResponse**](CampaignDiagnosticsCountsResponse.md) |  | [default to undefined]
**reach** | [**CampaignDiagnosticsReachResponse**](CampaignDiagnosticsReachResponse.md) |  | [default to undefined]
**zero_acquisition_stop_spend_micros** | **number** |  | [default to undefined]
**boundaries** | [**Array&lt;CampaignDiagnosticsBoundaryResponse&gt;**](CampaignDiagnosticsBoundaryResponse.md) |  | [default to undefined]
**campaigns** | [**Array&lt;CampaignDiagnosticResponse&gt;**](CampaignDiagnosticResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedCampaignDiagnosticsResponse } from 'flowhunt';

const instance: AmICitedCampaignDiagnosticsResponse = {
    start_date,
    end_date,
    currency_code,
    metric,
    ad_platform,
    available_platforms,
    capabilities,
    target_cpa_micros,
    target_source,
    method,
    window_includes_recent_days,
    counts,
    reach,
    zero_acquisition_stop_spend_micros,
    boundaries,
    campaigns,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
