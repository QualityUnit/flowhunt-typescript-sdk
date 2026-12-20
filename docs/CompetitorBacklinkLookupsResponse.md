# CompetitorBacklinkLookupsResponse

The stored competitor backlink lookups and competitors to look up.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lookups** | [**Array&lt;CompetitorBacklinkLookupSchema&gt;**](CompetitorBacklinkLookupSchema.md) |  | [optional] [default to undefined]
**suggestions** | **Array&lt;string&gt;** | The domain\&#39;s saved competitors | [optional] [default to undefined]
**stored_limit** | **number** | Competitors kept; the oldest is dropped | [default to undefined]
**lookup_cost** | **number** | Backlink lookups one run is charged | [default to undefined]

## Example

```typescript
import { CompetitorBacklinkLookupsResponse } from 'flowhunt';

const instance: CompetitorBacklinkLookupsResponse = {
    lookups,
    suggestions,
    stored_limit,
    lookup_cost,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
