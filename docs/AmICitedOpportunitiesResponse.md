# AmICitedOpportunitiesResponse

Source summaries and ranked findings in one common recovery unit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**OpportunityDateRange**](OpportunityDateRange.md) |  | [default to undefined]
**unit** | **string** |  | [default to undefined]
**sample_limit** | **number** |  | [default to undefined]
**types** | [**Array&lt;OpportunityTypeSummary&gt;**](OpportunityTypeSummary.md) |  | [default to undefined]
**items** | [**Array&lt;RankedOpportunity&gt;**](RankedOpportunity.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedOpportunitiesResponse } from 'flowhunt';

const instance: AmICitedOpportunitiesResponse = {
    date_range,
    unit,
    sample_limit,
    types,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
