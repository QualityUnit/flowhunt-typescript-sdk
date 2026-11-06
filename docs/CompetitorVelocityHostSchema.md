# CompetitorVelocityHostSchema

Windowed sitemap publishing activity for one scoped host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**has_data** | **boolean** |  | [default to undefined]
**observed_since** | **string** |  | [optional] [default to undefined]
**url_total** | **number** |  | [default to undefined]
**lastmod_coverage** | **number** |  | [default to undefined]
**edits_measurable** | **boolean** |  | [default to undefined]
**added** | **number** |  | [default to undefined]
**removed** | **number** |  | [default to undefined]
**edited** | **number** |  | [optional] [default to undefined]
**restamped_days** | **number** |  | [default to undefined]
**baseline_days** | **number** |  | [default to undefined]
**bulk_days** | **number** |  | [default to undefined]
**history_covers_window** | **boolean** |  | [default to undefined]

## Example

```typescript
import { CompetitorVelocityHostSchema } from 'flowhunt';

const instance: CompetitorVelocityHostSchema = {
    host,
    is_own_domain,
    has_data,
    observed_since,
    url_total,
    lastmod_coverage,
    edits_measurable,
    added,
    removed,
    edited,
    restamped_days,
    baseline_days,
    bulk_days,
    history_covers_window,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
