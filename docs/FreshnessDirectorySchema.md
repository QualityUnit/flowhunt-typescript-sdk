# FreshnessDirectorySchema

URL counts for one path prefix of one host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **string** |  | [default to undefined]
**depth** | **number** |  | [default to undefined]
**url_count** | **number** |  | [default to undefined]
**added** | **number** |  | [optional] [default to 0]
**removed** | **number** |  | [optional] [default to 0]
**median_lastmod_age_days** | **number** |  | [optional] [default to undefined]
**freshness_index** | **number** |  | [optional] [default to undefined]
**dated_url_count** | **number** |  | [optional] [default to 0]
**fresh_url_count** | **number** |  | [optional] [default to 0]
**fresh_share** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { FreshnessDirectorySchema } from 'flowhunt';

const instance: FreshnessDirectorySchema = {
    path,
    depth,
    url_count,
    added,
    removed,
    median_lastmod_age_days,
    freshness_index,
    dated_url_count,
    fresh_url_count,
    fresh_share,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
