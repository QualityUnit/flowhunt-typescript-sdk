# UptimeMonitorSchema

One uptime monitor row shaped for the frontend list/detail views.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**monitor_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**check_interval_seconds** | **number** |  | [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**is_homepage** | **boolean** |  | [default to undefined]
**expected_status_codes** | **string** |  | [default to undefined]
**keyword** | **string** |  | [optional] [default to undefined]
**keyword_must_be_absent** | **boolean** |  | [default to undefined]
**degraded_threshold_ms** | **number** |  | [default to undefined]
**http_method** | **string** |  | [optional] [default to 'GET']
**request_headers** | **{ [key: string]: string | null; }** |  | [optional] [default to undefined]
**request_body** | **string** |  | [optional] [default to undefined]
**alert_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**alert_channels** | [**Array&lt;UptimeAlertChannelSchema&gt;**](UptimeAlertChannelSchema.md) |  | [optional] [default to undefined]
**alert_on_degraded** | **boolean** |  | [optional] [default to false]
**realert_interval_seconds** | **number** |  | [optional] [default to undefined]
**monitor_type** | **string** |  | [optional] [default to 'http']
**tcp_host** | **string** |  | [optional] [default to undefined]
**tcp_port** | **number** |  | [optional] [default to undefined]
**dns_hostname** | **string** |  | [optional] [default to undefined]
**dns_record_type** | **string** |  | [optional] [default to undefined]
**dns_expected_values** | **Array&lt;string | null&gt;** |  | [optional] [default to undefined]
**transaction_steps** | **Array&lt;{ [key: string]: any; }&gt;** |  | [optional] [default to undefined]
**current_status** | **string** |  | [default to undefined]
**consecutive_failures** | **number** |  | [default to undefined]
**current_incident_id** | **string** |  | [optional] [default to undefined]
**last_checked_at** | **string** |  | [optional] [default to undefined]
**next_check_at** | **string** |  | [optional] [default to undefined]
**sla_target_pct** | **string** |  | [optional] [default to undefined]
**badge_token** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { UptimeMonitorSchema } from 'flowhunt';

const instance: UptimeMonitorSchema = {
    monitor_id,
    domain_id,
    url,
    check_interval_seconds,
    enabled,
    is_homepage,
    expected_status_codes,
    keyword,
    keyword_must_be_absent,
    degraded_threshold_ms,
    http_method,
    request_headers,
    request_body,
    alert_user_ids,
    alert_channels,
    alert_on_degraded,
    realert_interval_seconds,
    monitor_type,
    tcp_host,
    tcp_port,
    dns_hostname,
    dns_record_type,
    dns_expected_values,
    transaction_steps,
    current_status,
    consecutive_failures,
    current_incident_id,
    last_checked_at,
    next_check_at,
    sla_target_pct,
    badge_token,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
