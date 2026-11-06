# AmICitedFanOutHistoryResponse

How a prompt\'s fan-out set moved over the requested window.  Built from the append-only ``amicited_query_fanouts`` stream, so it survives the destructive regeneration that overwrites the fan-out table. Empty ``groups`` means no LLM-Scraper engine has reported fan-out for this prompt in the window — not an error.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**days** | **number** |  | [default to undefined]
**dates** | **Array&lt;string&gt;** |  | [default to undefined]
**totals** | **Array&lt;number&gt;** |  | [default to undefined]
**groups** | [**Array&lt;AmICitedFanOutHistoryGroup&gt;**](AmICitedFanOutHistoryGroup.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedFanOutHistoryResponse } from 'flowhunt';

const instance: AmICitedFanOutHistoryResponse = {
    prompt_id,
    workspace_id,
    domain_id,
    days,
    dates,
    totals,
    groups,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
