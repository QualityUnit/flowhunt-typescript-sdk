# MmmModelResult

Portable posterior-derived artifact; contains no executable serialization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **number** |  | [optional] [default to 1]
**engine** | **string** |  | [optional] [default to 'google-meridian']
**engine_version** | **string** |  | [default to undefined]
**model_version** | **string** |  | [default to undefined]
**trained_at** | **string** |  | [default to undefined]
**dataset_fingerprint** | **string** |  | [default to undefined]
**scope** | **string** |  | [optional] [default to 'national']
**purpose** | [**MmmPurpose**](MmmPurpose.md) |  | [optional] [default to undefined]
**experimental** | **boolean** |  | [optional] [default to false]
**materially_sensitive** | **boolean** |  | [optional] [default to false]
**currency** | **string** |  | [default to undefined]
**outcome** | **string** |  | [default to undefined]
**spend_window_start** | **string** |  | [default to undefined]
**spend_window_end** | **string** |  | [default to undefined]
**outcome_window_start** | **string** |  | [default to undefined]
**outcome_window_end** | **string** |  | [default to undefined]
**carryover_convention** | **string** |  | [default to undefined]
**assumptions** | **Array&lt;string&gt;** |  | [default to undefined]
**diagnostics** | [**MmmDiagnostics**](MmmDiagnostics.md) |  | [default to undefined]
**prior** | [**MmmPriorMetadata**](MmmPriorMetadata.md) |  | [optional] [default to undefined]
**sensitivity** | [**MmmPriorSensitivity**](MmmPriorSensitivity.md) |  | [optional] [default to undefined]
**channel_metrics** | [**Array&lt;ChannelMetric&gt;**](ChannelMetric.md) |  | [default to undefined]
**response_curves** | [**Array&lt;ChannelResponseCurve&gt;**](ChannelResponseCurve.md) |  | [default to undefined]
**time_series** | [**Array&lt;MmmTimePoint&gt;**](MmmTimePoint.md) |  | [default to undefined]
**channel_incremental_draws** | **{ [key: string]: Array&lt;number&gt;; }** |  | [default to undefined]
**weekly_channel_incremental_draws** | **{ [key: string]: { [key: string]: Array&lt;number&gt;; }; }** |  | [default to undefined]
**response_curve_draws** | **{ [key: string]: { [key: string]: Array&lt;number&gt;; }; }** |  | [default to undefined]

## Example

```typescript
import { MmmModelResult } from 'flowhunt';

const instance: MmmModelResult = {
    schema_version,
    engine,
    engine_version,
    model_version,
    trained_at,
    dataset_fingerprint,
    scope,
    purpose,
    experimental,
    materially_sensitive,
    currency,
    outcome,
    spend_window_start,
    spend_window_end,
    outcome_window_start,
    outcome_window_end,
    carryover_convention,
    assumptions,
    diagnostics,
    prior,
    sensitivity,
    channel_metrics,
    response_curves,
    time_series,
    channel_incremental_draws,
    weekly_channel_incremental_draws,
    response_curve_draws,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
