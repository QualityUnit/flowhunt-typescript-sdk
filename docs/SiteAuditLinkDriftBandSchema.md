# SiteAuditLinkDriftBandSchema

One fixed 0.1-wide bucket of every internal link\'s ``drift_from_destination``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**range_start** | **number** |  | [default to undefined]
**range_end** | **number** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**organic_clicks** | **number** |  | [default to undefined]
**organic_impressions** | **number** |  | [default to undefined]

## Example

```typescript
import { SiteAuditLinkDriftBandSchema } from 'flowhunt';

const instance: SiteAuditLinkDriftBandSchema = {
    range_start,
    range_end,
    links,
    avg_position,
    organic_clicks,
    organic_impressions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
