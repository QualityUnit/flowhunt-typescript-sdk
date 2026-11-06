# AmICitedCompetitorStructureResponse

Structural host summaries and paged competitor section gaps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **string** |  | [default to undefined]
**depth** | **number** |  | [default to undefined]
**hosts** | [**Array&lt;CompetitorStructureHostSchema&gt;**](CompetitorStructureHostSchema.md) |  | [optional] [default to undefined]
**gaps** | [**Array&lt;CompetitorStructureGapSchema&gt;**](CompetitorStructureGapSchema.md) |  | [optional] [default to undefined]
**gaps_total** | **number** |  | [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCompetitorStructureResponse } from 'flowhunt';

const instance: AmICitedCompetitorStructureResponse = {
    own_host,
    depth,
    hosts,
    gaps,
    gaps_total,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
