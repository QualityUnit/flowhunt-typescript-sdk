# AmICitedGA4SettingsResponse

Resolved retention and attribution settings plus stored-data details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**retention_days** | **number** |  | [default to undefined]
**default_retention_days** | **number** |  | [optional] [default to 396]
**attribution_lookback_days** | **number** |  | [default to undefined]
**conversion_count_tolerance** | **number** |  | [default to undefined]
**revenue_tolerance_micros** | **number** |  | [default to undefined]
**ad_cost_tolerance_micros** | **number** |  | [default to undefined]
**direct_unattributed_share_move_threshold** | **number** |  | [default to undefined]
**default_conversion_count_tolerance** | **number** |  | [optional] [default to 0]
**default_revenue_tolerance_micros** | **number** |  | [optional] [default to 1]
**default_ad_cost_tolerance_micros** | **number** |  | [optional] [default to 1]
**default_direct_unattributed_share_move_threshold** | **number** |  | [optional] [default to 0.15]
**default_attribution_lookback_days** | **number** |  | [optional] [default to 90]
**stored_row_count** | **number** |  | [optional] [default to undefined]
**estimated_logical_bytes** | **number** |  | [optional] [default to undefined]
**retained_fields** | **Array&lt;string&gt;** |  | [default to undefined]
**personal_data_fields** | [**Array&lt;AmICitedGA4PersonalDataField&gt;**](AmICitedGA4PersonalDataField.md) |  | [default to undefined]
**leftover_event_params** | **string** |  | [default to undefined]
**dropped_data** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedGA4SettingsResponse } from 'flowhunt';

const instance: AmICitedGA4SettingsResponse = {
    workspace_id,
    domain_id,
    retention_days,
    default_retention_days,
    attribution_lookback_days,
    conversion_count_tolerance,
    revenue_tolerance_micros,
    ad_cost_tolerance_micros,
    direct_unattributed_share_move_threshold,
    default_conversion_count_tolerance,
    default_revenue_tolerance_micros,
    default_ad_cost_tolerance_micros,
    default_direct_unattributed_share_move_threshold,
    default_attribution_lookback_days,
    stored_row_count,
    estimated_logical_bytes,
    retained_fields,
    personal_data_fields,
    leftover_event_params,
    dropped_data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
