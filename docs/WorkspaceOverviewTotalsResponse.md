# WorkspaceOverviewTotalsResponse

Serialize available current totals and comparable workspace history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organic_current** | **number** |  | [optional] [default to undefined]
**organic_previous** | **number** |  | [optional] [default to undefined]
**organic_delta_percent** | **number** |  | [optional] [default to undefined]
**organic_coverage_count** | **number** |  | [optional] [default to 0]
**organic_missing_domain_count** | **number** |  | [optional] [default to 0]
**organic_current_start** | **string** |  | [optional] [default to undefined]
**organic_current_end** | **string** |  | [optional] [default to undefined]
**organic_previous_start** | **string** |  | [optional] [default to undefined]
**organic_previous_end** | **string** |  | [optional] [default to undefined]
**median_ai_share_of_voice_percent** | **number** |  | [optional] [default to undefined]
**audit_failed_count** | **number** |  | [optional] [default to 0]
**uptime_percentage** | **number** |  | [optional] [default to undefined]
**uptime_eligible_checks** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { WorkspaceOverviewTotalsResponse } from 'flowhunt';

const instance: WorkspaceOverviewTotalsResponse = {
    organic_current,
    organic_previous,
    organic_delta_percent,
    organic_coverage_count,
    organic_missing_domain_count,
    organic_current_start,
    organic_current_end,
    organic_previous_start,
    organic_previous_end,
    median_ai_share_of_voice_percent,
    audit_failed_count,
    uptime_percentage,
    uptime_eligible_checks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
