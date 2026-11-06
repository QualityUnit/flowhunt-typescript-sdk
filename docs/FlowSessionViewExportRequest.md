# FlowSessionViewExportRequest

Search-scoped CSV export of chatbot session views.  Inherits every filter on ``FlowSessionViewSearchRequest`` so the export uses the exact same scope the caller currently sees in the History > Chatbots history grid. ``columns`` picks which columns land in the CSV; ``limit`` / ``pagination`` from the parent are ignored — the service enforces its own cap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**chatbot_id** | **string** |  | [optional] [default to undefined]
**flow_id** | **string** |  | [optional] [default to undefined]
**tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**limit** | **number** |  | [optional] [default to undefined]
**created_at_filter** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**last_message_at_filter** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**duration_filter** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**msg_count_filter** | **number** |  | [optional] [default to undefined]
**credits_filter** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**chatbot_name** | **string** |  | [optional] [default to undefined]
**flow_name** | **string** |  | [optional] [default to undefined]
**ipaddress_filter** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**pagination** | [**Pagination**](Pagination.md) |  | [optional] [default to undefined]
**stable_session_cursor** | **boolean** | Use session_id as the unique cursor tie-breaker. When enabled, pagination.scroll_id must be the last returned session_id. | [optional] [default to false]
**positive_feedback** | **number** |  | [optional] [default to undefined]
**negative_feedback** | **number** |  | [optional] [default to undefined]
**error_message** | **number** |  | [optional] [default to undefined]
**status_filter** | **string** |  | [optional] [default to undefined]
**escalated_filter** | **boolean** |  | [optional] [default to undefined]
**exclude_tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**columns** | [**Array&lt;FlowSessionExportColumn&gt;**](FlowSessionExportColumn.md) |  | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionViewExportRequest } from 'flowhunt';

const instance: FlowSessionViewExportRequest = {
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
    columns,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
