# AmICitedSiteOperatorsResponse

The domains the window\'s ``site:`` searches name, and what from.  Deliberately does not echo the window back: the request carried it, and a field nothing renders is a field nothing keeps honest. ``domain_name`` is the exception, because the report states which host its own-domain rows were matched against.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**searches_analysed** | **number** |  | [default to undefined]
**truncated** | **boolean** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**lengths** | [**AmICitedSearchLengthResponse**](AmICitedSearchLengthResponse.md) |  | [default to undefined]
**rows** | [**Array&lt;AmICitedSiteOperatorRowResponse&gt;**](AmICitedSiteOperatorRowResponse.md) |  | [optional] [default to undefined]
**include_total** | **number** |  | [default to undefined]
**exclude_total** | **number** |  | [default to undefined]
**timelines** | [**Array&lt;AmICitedSiteOperatorTimelineResponse&gt;**](AmICitedSiteOperatorTimelineResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSiteOperatorsResponse } from 'flowhunt';

const instance: AmICitedSiteOperatorsResponse = {
    searches_analysed,
    truncated,
    domain_name,
    lengths,
    rows,
    include_total,
    exclude_total,
    timelines,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
