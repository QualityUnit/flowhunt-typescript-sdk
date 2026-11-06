# AmICitedCompetitorVelocityResponse

Window bounds, host summaries and paged section velocity.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **string** |  | [default to undefined]
**days** | **number** |  | [default to undefined]
**since** | **string** |  | [default to undefined]
**until** | **string** |  | [default to undefined]
**depth** | **number** |  | [default to undefined]
**hosts** | [**Array&lt;CompetitorVelocityHostSchema&gt;**](CompetitorVelocityHostSchema.md) |  | [optional] [default to undefined]
**sections** | [**Array&lt;CompetitorVelocitySectionSchema&gt;**](CompetitorVelocitySectionSchema.md) |  | [optional] [default to undefined]
**sections_total** | **number** |  | [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCompetitorVelocityResponse } from 'flowhunt';

const instance: AmICitedCompetitorVelocityResponse = {
    own_host,
    days,
    since,
    until,
    depth,
    hosts,
    sections,
    sections_total,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
