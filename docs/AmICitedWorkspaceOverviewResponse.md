# AmICitedWorkspaceOverviewResponse

One whole-workspace response; `items` is the MCP pageable subject.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;WorkspaceOverviewItemResponse&gt;**](WorkspaceOverviewItemResponse.md) |  | [default to undefined]
**generated_at** | **string** |  | [default to undefined]
**total_domains** | **number** |  | [default to undefined]
**attention_domain_count** | **number** |  | [default to undefined]
**attention_complete** | **boolean** |  | [default to undefined]
**period** | [**WorkspaceOverviewPeriod**](WorkspaceOverviewPeriod.md) |  | [default to undefined]
**totals** | [**WorkspaceOverviewTotalsResponse**](WorkspaceOverviewTotalsResponse.md) |  | [default to undefined]
**components** | [**{ [key: string]: ComponentAvailability; }**](ComponentAvailability.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedWorkspaceOverviewResponse } from 'flowhunt';

const instance: AmICitedWorkspaceOverviewResponse = {
    items,
    generated_at,
    total_domains,
    attention_domain_count,
    attention_complete,
    period,
    totals,
    components,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
