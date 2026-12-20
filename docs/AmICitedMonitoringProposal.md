# AmICitedMonitoringProposal

Rows affected by a monitoring preview.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** |  | [default to undefined]
**scope** | **string** |  | [optional] [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**prompts** | [**Array&lt;AmICitedMonitoringProposalPrompt&gt;**](AmICitedMonitoringProposalPrompt.md) |  | [optional] [default to undefined]
**update_duplicates** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedMonitoringProposal } from 'flowhunt';

const instance: AmICitedMonitoringProposal = {
    kind,
    scope,
    prompt_ids,
    prompts,
    update_duplicates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
