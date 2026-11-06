# UptimeMonitorUpdateRequest

Payload for updating a monitor\'s mutable configuration.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_interval_seconds** | **number** |  | [optional] [default to undefined]
**expected_status_codes** | **string** |  | [optional] [default to undefined]
**keyword** | **string** |  | [optional] [default to undefined]
**keyword_must_be_absent** | **boolean** |  | [optional] [default to undefined]
**degraded_threshold_ms** | **number** |  | [optional] [default to undefined]
**http_method** | **string** |  | [optional] [default to undefined]
**request_headers** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**request_body** | **string** |  | [optional] [default to undefined]
**alert_user_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**alert_channels** | [**Array&lt;UptimeAlertChannelRequest&gt;**](UptimeAlertChannelRequest.md) |  | [optional] [default to undefined]
**alert_on_degraded** | **boolean** |  | [optional] [default to undefined]
**realert_interval_seconds** | **number** |  | [optional] [default to undefined]
**sla_target_pct** | [**SlaTargetPct**](SlaTargetPct.md) |  | [optional] [default to undefined]
**monitor_type** | **string** |  | [optional] [default to undefined]
**tcp_host** | **string** |  | [optional] [default to undefined]
**tcp_port** | **number** |  | [optional] [default to undefined]
**dns_hostname** | **string** |  | [optional] [default to undefined]
**dns_record_type** | **string** |  | [optional] [default to undefined]
**dns_expected_values** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**transaction_steps** | [**Array&lt;UptimeTransactionStepRequest&gt;**](UptimeTransactionStepRequest.md) |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeMonitorUpdateRequest } from 'flowhunt';

const instance: UptimeMonitorUpdateRequest = {
    check_interval_seconds,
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
    sla_target_pct,
    monitor_type,
    tcp_host,
    tcp_port,
    dns_hostname,
    dns_record_type,
    dns_expected_values,
    transaction_steps,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
