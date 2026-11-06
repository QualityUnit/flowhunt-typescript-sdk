# FreshnessDaySchema

One host\'s row for one calendar day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**day** | **string** |  | [default to undefined]
**url_total** | **number** |  | [default to undefined]
**added_count** | **number** |  | [optional] [default to undefined]
**removed_count** | **number** |  | [optional] [default to undefined]
**unchanged_count** | **number** |  | [optional] [default to undefined]
**lastmod_changed_count** | **number** |  | [optional] [default to undefined]
**lastmod_coverage** | **number** |  | [optional] [default to 0.0]
**median_lastmod_age_days** | **number** |  | [optional] [default to undefined]
**stale_share_365d** | **number** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to 'ok']
**is_baseline** | **boolean** |  | [optional] [default to false]
**truncated** | **boolean** |  | [optional] [default to false]
**suspect_drop** | **boolean** |  | [optional] [default to false]
**fetch_error** | **string** |  | [optional] [default to undefined]
**freshness_index** | **number** |  | [optional] [default to undefined]
**freshness_confidence** | **number** |  | [optional] [default to 0.0]

## Example

```typescript
import { FreshnessDaySchema } from 'flowhunt';

const instance: FreshnessDaySchema = {
    host,
    day,
    url_total,
    added_count,
    removed_count,
    unchanged_count,
    lastmod_changed_count,
    lastmod_coverage,
    median_lastmod_age_days,
    stale_share_365d,
    status,
    is_baseline,
    truncated,
    suspect_drop,
    fetch_error,
    freshness_index,
    freshness_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
