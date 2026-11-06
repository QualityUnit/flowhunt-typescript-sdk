# FreshnessHostSchema

One host\'s standing in the leaderboard.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**url_total** | **number** |  | [default to undefined]
**delta_7d** | **number** |  | [optional] [default to undefined]
**delta_30d** | **number** |  | [optional] [default to undefined]
**added_per_day** | **number** |  | [optional] [default to undefined]
**removed_per_day** | **number** |  | [optional] [default to undefined]
**freshness_index** | **number** |  | [optional] [default to undefined]
**freshness_subscores** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**freshness_confidence** | **number** |  | [optional] [default to 0.0]
**index_version** | **number** |  | [optional] [default to 1]
**lastmod_coverage** | **number** |  | [optional] [default to 0.0]
**lastmod_buckets** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**sparkline** | **Array&lt;number | null&gt;** |  | [optional] [default to undefined]
**last_run_day** | **string** |  | [optional] [default to undefined]
**data_age_days** | **number** |  | [optional] [default to 0]
**status** | **string** |  | [optional] [default to 'pending']
**has_data** | **boolean** |  | [optional] [default to false]
**suspect_drop** | **boolean** |  | [optional] [default to false]
**is_baseline** | **boolean** |  | [optional] [default to false]
**truncated** | **boolean** |  | [optional] [default to false]
**sitemaps_failed** | **number** |  | [optional] [default to 0]
**fetch_error** | **string** |  | [optional] [default to undefined]
**next_recheck_at** | **string** |  | [optional] [default to undefined]
**can_recheck** | **boolean** |  | [optional] [default to true]

## Example

```typescript
import { FreshnessHostSchema } from 'flowhunt';

const instance: FreshnessHostSchema = {
    host,
    is_own_domain,
    url_total,
    delta_7d,
    delta_30d,
    added_per_day,
    removed_per_day,
    freshness_index,
    freshness_subscores,
    freshness_confidence,
    index_version,
    lastmod_coverage,
    lastmod_buckets,
    sparkline,
    last_run_day,
    data_age_days,
    status,
    has_data,
    suspect_drop,
    is_baseline,
    truncated,
    sitemaps_failed,
    fetch_error,
    next_recheck_at,
    can_recheck,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
