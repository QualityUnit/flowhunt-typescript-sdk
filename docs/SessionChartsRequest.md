# SessionChartsRequest

Session charts scoped by the same filters as the history grid.  ``ChartsFeedbackRequest`` alone is date-only, so the metrics tiles and the chart on /aistudio/chatbot-history contradicted the filtered table beside them (issue #7498). Inheriting every ``FlowSessionViewSearchRequest`` filter keeps both surfaces on one scope; ``extra=\"forbid\"`` makes a filter this endpoint cannot honour a 422 instead of a silent drop — the very failure mode that hid the bug. Kept separate from ``ChartsFeedbackRequest`` rather than widening it, because /chart_tool_calls shares that model and does not apply these filters — widening it would spread the same accept-and-ignore defect to it. /chart_session_duration uses this model too.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chatbot_id** | [**ChatbotId**](ChatbotId.md) |  | [optional] [default to undefined]
**flow_id** | [**FlowId**](FlowId.md) |  | [optional] [default to undefined]
**tags** | [**Tags**](Tags.md) |  | [optional] [default to undefined]
**limit** | [**Limit**](Limit.md) |  | [optional] [default to undefined]
**created_at_filter** | [**CreatedAtFilter**](CreatedAtFilter.md) |  | [optional] [default to undefined]
**last_message_at_filter** | [**LastMessageAtFilter**](LastMessageAtFilter.md) |  | [optional] [default to undefined]
**duration_filter** | [**DurationFilter**](DurationFilter.md) |  | [optional] [default to undefined]
**msg_count_filter** | [**MsgCountFilter**](MsgCountFilter.md) |  | [optional] [default to undefined]
**credits_filter** | [**CreditsFilter**](CreditsFilter.md) |  | [optional] [default to undefined]
**chatbot_name** | [**ChatbotName**](ChatbotName.md) |  | [optional] [default to undefined]
**flow_name** | [**FlowName**](FlowName.md) |  | [optional] [default to undefined]
**ipaddress_filter** | [**IpaddressFilter**](IpaddressFilter.md) |  | [optional] [default to undefined]
**pagination** | [**SessionChartsRequestPagination**](SessionChartsRequestPagination.md) |  | [optional] [default to undefined]
**stable_session_cursor** | **boolean** | Use session_id as the unique cursor tie-breaker. When enabled, pagination.scroll_id must be the last returned session_id. | [optional] [default to false]
**positive_feedback** | [**PositiveFeedback**](PositiveFeedback.md) |  | [optional] [default to undefined]
**negative_feedback** | [**NegativeFeedback**](NegativeFeedback.md) |  | [optional] [default to undefined]
**error_message** | [**ErrorMessage**](ErrorMessage.md) |  | [optional] [default to undefined]
**status_filter** | [**StatusFilter**](StatusFilter.md) |  | [optional] [default to undefined]
**escalated_filter** | [**EscalatedFilter**](EscalatedFilter.md) |  | [optional] [default to undefined]
**exclude_tags** | [**ExcludeTags**](ExcludeTags.md) |  | [optional] [default to undefined]
**start_date** | [**StartDate**](StartDate.md) |  | [optional] [default to undefined]
**end_date** | [**EndDate**](EndDate.md) |  | [optional] [default to undefined]

## Example

```typescript
import { SessionChartsRequest } from 'flowhunt';

const instance: SessionChartsRequest = {
    chatbot_id,
    flow_id,
    tags,
    limit,
    created_at_filter,
    last_message_at_filter,
    duration_filter,
    msg_count_filter,
    credits_filter,
    chatbot_name,
    flow_name,
    ipaddress_filter,
    pagination,
    stable_session_cursor,
    positive_feedback,
    negative_feedback,
    error_message,
    status_filter,
    escalated_filter,
    exclude_tags,
    start_date,
    end_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
