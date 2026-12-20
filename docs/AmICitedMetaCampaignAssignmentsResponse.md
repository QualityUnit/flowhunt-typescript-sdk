# AmICitedMetaCampaignAssignmentsResponse

The mapped accounts\' campaigns under the saved or a proposed scope.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | [**AmICitedMetaCampaignScope**](AmICitedMetaCampaignScope.md) |  | [optional] [default to undefined]
**domain_host** | **string** |  | [optional] [default to undefined]
**campaigns** | [**Array&lt;AmICitedMetaCampaignAssignment&gt;**](AmICitedMetaCampaignAssignment.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedMetaCampaignAssignmentsResponse } from 'flowhunt';

const instance: AmICitedMetaCampaignAssignmentsResponse = {
    scope,
    domain_host,
    campaigns,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
