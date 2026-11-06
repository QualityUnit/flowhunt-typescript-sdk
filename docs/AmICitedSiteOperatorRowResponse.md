# AmICitedSiteOperatorRowResponse

One domain at one polarity, and the traffic of the searches naming it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site** | **string** |  | [default to undefined]
**polarity** | [**SiteOperatorPolarity**](SiteOperatorPolarity.md) |  | [default to undefined]
**query_count** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedSiteOperatorRowResponse } from 'flowhunt';

const instance: AmICitedSiteOperatorRowResponse = {
    site,
    polarity,
    query_count,
    impressions,
    clicks,
    ctr,
    position,
    is_own_domain,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
