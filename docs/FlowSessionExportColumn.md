# FlowSessionExportColumn

Columns selectable in the chatbot history CSV export.  Values are the exact CSV header strings emitted for each column and mirror the field names on ``FlowSessionViewResponse`` — except ``chat_history_link``, which is computed from ``workspace_id`` + ``session_id`` at export time rather than existing on the response.

## Enum

* `SessionId` (value: `'session_id'`)

* `ChatSessionTitle` (value: `'chat_session_title'`)

* `FlowId` (value: `'flow_id'`)

* `FlowName` (value: `'flow_name'`)

* `ChatbotId` (value: `'chatbot_id'`)

* `ChatbotName` (value: `'chatbot_name'`)

* `CreatedAt` (value: `'created_at'`)

* `LastMsgAt` (value: `'last_msg_at'`)

* `Duration` (value: `'duration'`)

* `MsgCount` (value: `'msg_count'`)

* `ErrorMessageCount` (value: `'error_message_count'`)

* `PositiveFeedbackCount` (value: `'positive_feedback_count'`)

* `NegativeFeedbackCount` (value: `'negative_feedback_count'`)

* `Credits` (value: `'credits'`)

* `Tags` (value: `'tags'`)

* `Url` (value: `'url'`)

* `Ipaddress` (value: `'ipaddress'`)

* `InitialInputMessage` (value: `'initial_input_message'`)

* `ExecutedOn` (value: `'executed_on'`)

* `RunnerName` (value: `'runner_name'`)

* `Variables` (value: `'variables'`)

* `ChatHistoryLink` (value: `'chat_history_link'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
