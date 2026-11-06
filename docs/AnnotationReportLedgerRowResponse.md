# AnnotationReportLedgerRowResponse

Represent append-only evidence for one annotation expectation checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation_id** | **string** |  | [default to undefined]
**expectation_id** | **string** |  | [default to undefined]
**checkpoint_id** | **string** |  | [default to undefined]
**evaluation_id** | **string** |  | [default to undefined]
**event_date** | **string** |  | [default to undefined]
**evaluate_on** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**creator** | **string** |  | [default to undefined]
**scope_type** | **string** |  | [default to undefined]
**scope_label** | **string** |  | [default to undefined]
**metric_key** | **string** |  | [default to undefined]
**metric_label** | **string** |  | [default to undefined]
**channel** | **string** |  | [default to undefined]
**unit** | **string** |  | [default to undefined]
**condition** | **string** |  | [default to undefined]
**baseline_start** | **string** |  | [default to undefined]
**baseline_end** | **string** |  | [default to undefined]
**post_start** | **string** |  | [default to undefined]
**post_end** | **string** |  | [default to undefined]
**baseline_value** | [**BaselineValue**](BaselineValue.md) |  | [default to undefined]
**post_value** | [**PostValue**](PostValue.md) |  | [default to undefined]
**delta_absolute** | [**DeltaAbsolute**](DeltaAbsolute.md) |  | [default to undefined]
**delta_percent** | [**DeltaPercent**](DeltaPercent.md) |  | [default to undefined]
**reference_delta_percent** | [**ReferenceDeltaPercent**](ReferenceDeltaPercent.md) |  | [default to undefined]
**net_delta_percent** | [**NetDeltaPercent**](NetDeltaPercent.md) |  | [default to undefined]
**checkpoint_status** | **string** |  | [default to undefined]
**automatic_verdict** | **string** |  | [default to undefined]
**final_verdict** | **string** |  | [default to undefined]
**override_reason** | **string** |  | [default to undefined]
**override_actor** | **string** |  | [default to undefined]
**inconclusive_reason** | **string** |  | [default to undefined]
**method_version** | **number** |  | [default to undefined]
**sample_size** | **number** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**production_cost_micros** | **number** |  | [default to undefined]
**cost_currency_code** | **string** |  | [default to undefined]
**reference_scope** | **string** |  | [default to undefined]
**daily_series** | [**Array&lt;AnnotationReportDailyPointResponse&gt;**](AnnotationReportDailyPointResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationReportLedgerRowResponse } from 'flowhunt';

const instance: AnnotationReportLedgerRowResponse = {
    annotation_id,
    expectation_id,
    checkpoint_id,
    evaluation_id,
    event_date,
    evaluate_on,
    title,
    category,
    creator,
    scope_type,
    scope_label,
    metric_key,
    metric_label,
    channel,
    unit,
    condition,
    baseline_start,
    baseline_end,
    post_start,
    post_end,
    baseline_value,
    post_value,
    delta_absolute,
    delta_percent,
    reference_delta_percent,
    net_delta_percent,
    checkpoint_status,
    automatic_verdict,
    final_verdict,
    override_reason,
    override_actor,
    inconclusive_reason,
    method_version,
    sample_size,
    currency_code,
    production_cost_micros,
    cost_currency_code,
    reference_scope,
    daily_series,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
