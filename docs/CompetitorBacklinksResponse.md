# CompetitorBacklinksResponse

The stored backlinks of one competitor (#11428).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** |  | [default to undefined]
**competitor** | **string** |  | [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**previous_fetched_at** | **string** |  | [optional] [default to undefined]
**summary** | [**CompetitorBacklinkSummarySchema**](CompetitorBacklinkSummarySchema.md) |  | [optional] [default to undefined]
**sites_total** | **number** | Referring sites in the index | [optional] [default to 0]
**links_total** | **number** | Backlinks in the index | [optional] [default to 0]
**sites_limit** | **number** |  | [default to undefined]
**links_limit** | **number** |  | [default to undefined]
**sites** | [**Array&lt;CompetitorReferringSiteSchema&gt;**](CompetitorReferringSiteSchema.md) |  | [optional] [default to undefined]
**links** | [**Array&lt;CompetitorLinkSchema&gt;**](CompetitorLinkSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorBacklinksResponse } from 'flowhunt';

const instance: CompetitorBacklinksResponse = {
    state,
    competitor,
    fetched_at,
    previous_fetched_at,
    summary,
    sites_total,
    links_total,
    sites_limit,
    links_limit,
    sites,
    links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
