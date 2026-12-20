# BacklinkSchema

One monitored backlink and its latest observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**source_url** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**check_interval_seconds** | **number** |  | [default to undefined]
**source_metrics** | [**BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional] [default to undefined]
**source_metrics_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [optional] [default to undefined]
**source_domain_rank** | **number** |  | [optional] [default to undefined]
**render_with_browser** | **boolean** |  | [optional] [default to false]
**last_check_method** | **string** |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**current_status** | **string** |  | [default to undefined]
**consecutive_failures** | **number** |  | [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]
**rel_attributes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**issues** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**source_status_code** | **number** |  | [optional] [default to undefined]
**destination_status_code** | **number** |  | [optional] [default to undefined]
**destination_final_url** | **string** |  | [optional] [default to undefined]
**relevancy_score** | **number** |  | [optional] [default to undefined]
**last_error** | **string** |  | [optional] [default to undefined]
**link_created_at** | **string** |  | [optional] [default to undefined]
**partner_id** | **string** |  | [optional] [default to undefined]
**owner_user_id** | **string** |  | [optional] [default to undefined]
**cost_amount** | **number** |  | [optional] [default to undefined]
**cost_currency** | **string** |  | [optional] [default to undefined]
**first_seen_at** | **string** |  | [optional] [default to undefined]
**last_seen_at** | **string** |  | [optional] [default to undefined]
**lost_at** | **string** |  | [optional] [default to undefined]
**last_checked_at** | **string** |  | [optional] [default to undefined]
**last_status_change_at** | **string** |  | [optional] [default to undefined]
**next_check_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { BacklinkSchema } from 'flowhunt';

const instance: BacklinkSchema = {
    backlink_id,
    domain_id,
    source_url,
    destination_url,
    note,
    check_interval_seconds,
    source_metrics,
    source_metrics_state,
    source_domain_rank,
    render_with_browser,
    last_check_method,
    enabled,
    current_status,
    consecutive_failures,
    anchor_text,
    rel_attributes,
    issues,
    source_status_code,
    destination_status_code,
    destination_final_url,
    relevancy_score,
    last_error,
    link_created_at,
    partner_id,
    owner_user_id,
    cost_amount,
    cost_currency,
    first_seen_at,
    last_seen_at,
    lost_at,
    last_checked_at,
    last_status_change_at,
    next_check_at,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
