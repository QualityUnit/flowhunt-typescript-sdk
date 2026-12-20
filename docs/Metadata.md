# Metadata

Metadata

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message_id** | **string** | Message ID | [default to undefined]
**message** | **string** | User-facing message explaining why access is needed | [default to '']
**sender** | [**HumanAgentSender**](HumanAgentSender.md) |  | [optional] [default to undefined]
**tool_name** | **string** | Name of the tool requiring approval | [default to undefined]
**loading_desc** | **string** | Loading description | [default to undefined]
**icon** | **string** |  | [optional] [default to undefined]
**color** | **string** |  | [optional] [default to undefined]
**detailed_description** | **string** |  | [optional] [default to undefined]
**feedback_message_id** | **string** | Message ID | [default to undefined]
**feedback** | [**MessageFeedback**](MessageFeedback.md) |  | [optional] [default to undefined]
**agent_query** | **string** | Tool input arguments | [default to undefined]
**tool_response** | **string** | Tool response | [default to undefined]
**task_name** | **string** |  | [default to undefined]
**task_input** | **string** |  | [default to undefined]
**agent** | **string** |  | [default to undefined]
**task_response** | **string** |  | [default to undefined]
**artefacts** | [**Array&lt;FlowSessionArtefactInfo&gt;**](FlowSessionArtefactInfo.md) | List of artefact files created by agent | [default to undefined]
**cot_id** | **string** | Unique CoT identifier for updates | [default to undefined]
**content** | **string** | Chain of thought / reasoning text | [default to undefined]
**agent_name** | **string** | Name of the agent | [default to undefined]
**agent_type** | **string** | Agent type: supervisor, lead, or worker | [default to undefined]
**model** | **string** | LLM model name used by the agent | [default to undefined]
**task** | **string** | The full prompt sent to the subagent. | [default to undefined]
**started_by** | **string** | Name of the agent that initiated this delegation. | [default to undefined]
**target_agent** | **string** | Name of the subagent receiving the task. | [default to undefined]
**todo_id** | **string** | Unique todo list identifier for updates | [default to undefined]
**todos** | [**Array&lt;TodoItem&gt;**](TodoItem.md) | List of todo items | [default to undefined]
**action_description** | **string** |  | [optional] [default to undefined]
**duration_ms** | **number** |  | [optional] [default to undefined]
**stage** | **string** | Initialization stage (e.g., \&#39;starting\&#39;, \&#39;creating_agent\&#39;, \&#39;ready\&#39;) | [default to undefined]
**hook_id** | **string** | Hook ID for resuming the hook | [default to undefined]
**hook_name** | **string** | Internal pyworkflow hook name | [default to undefined]
**prompt_message** | **string** | Message to show the user | [default to undefined]
**can_go_back** | **boolean** | Whether the visitor can go back to the previous anchor | [default to undefined]
**back_keywords** | **Array&lt;string&gt;** | The current anchor\&#39;s Back Keywords, empty when it does not allow Back. The chat disables buttons that send one of them while &#x60;&#x60;can_go_back&#x60;&#x60; is false | [optional] [default to undefined]
**went_back** | **boolean** | True when a step back emitted the event. The chat ends the turn here unless &#x60;&#x60;asks_again&#x60;&#x60; is set | [optional] [default to false]
**asks_again** | **boolean** | True when a run follows the step back to ask the previous anchor\&#39;s question again, so the chat keeps waiting for it | [optional] [default to false]
**replay_message_ids** | **Array&lt;string&gt;** | On a step back that does not ask again, the &#x60;&#x60;message_id&#x60;&#x60; of each message the bot sent right after the previous anchor, in order. The chat shows those messages again; no copies are sent | [optional] [default to undefined]
**script** | **string** | JS expression to evaluate in the visitor\&#39;s browser | [default to undefined]
**timeout_ms** | **number** | Maximum time the widget should wait before returning a timeout error | [optional] [default to 5000]
**request_id** | **string** | Correlates the request with the response posted back from the widget | [default to undefined]
**hitl_id** | **string** | HITL request ID for correlation | [optional] [default to '']
**tool_args** | **{ [key: string]: any; }** | Arguments the tool would be called with | [default to undefined]
**tool_description** | **string** | Description of the tool | [optional] [default to '']
**channel** | **string** | Notification channel type | [optional] [default to 'flowhunt']
**channel_config** | **{ [key: string]: any; }** | Channel-specific configuration | [optional] [default to undefined]
**action_id** | **string** | Action ID | [default to undefined]
**component_id** | **string** | Component ID | [default to undefined]
**component_type** | **string** | Component name | [default to undefined]
**component_display_name** | **string** |  | [optional] [default to undefined]
**component_icon** | **string** |  | [optional] [default to undefined]
**parameter_values** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**source_component_id** | **string** | Source component ID | [default to undefined]
**target_component_id** | **string** | Target component ID | [default to undefined]
**source_field_name** | **string** |  | [optional] [default to undefined]
**target_field_name** | **string** |  | [optional] [default to undefined]
**flow_name** | **string** | Agent name | [default to undefined]
**flow_description** | **string** |  | [optional] [default to undefined]
**flow_id** | **string** | Agent ID | [default to undefined]
**file_id** | **string** | File ID | [default to undefined]
**file_name** | **string** | File name | [default to undefined]
**file_type** | **string** |  | [optional] [default to undefined]
**document_type** | **string** | Type of document (e.g., google_sheets) | [default to undefined]
**_private** | **boolean** | Stored in the private bucket | [optional] [default to false]
**slug** | **string** | Integration slug that is missing | [default to undefined]
**integration_url** | **string** | URL for the user to set up the integration | [default to undefined]
**document_id** | **string** | ID of the document requiring access | [default to undefined]
**auth_request_id** | **string** |  | [default to undefined]
**connector_id** | **string** |  | [default to undefined]
**connector_name** | **string** |  | [default to undefined]
**provider_label** | **string** |  | [optional] [default to undefined]
**authorization_url** | **string** |  | [optional] [default to '']
**expires_at** | **string** |  | [default to undefined]

## Example

```typescript
import { Metadata } from 'flowhunt';

const instance: Metadata = {
    message_id,
    message,
    sender,
    tool_name,
    loading_desc,
    icon,
    color,
    detailed_description,
    feedback_message_id,
    feedback,
    agent_query,
    tool_response,
    task_name,
    task_input,
    agent,
    task_response,
    artefacts,
    cot_id,
    content,
    agent_name,
    agent_type,
    model,
    task,
    started_by,
    target_agent,
    todo_id,
    todos,
    action_description,
    duration_ms,
    stage,
    hook_id,
    hook_name,
    prompt_message,
    can_go_back,
    back_keywords,
    went_back,
    asks_again,
    replay_message_ids,
    script,
    timeout_ms,
    request_id,
    hitl_id,
    tool_args,
    tool_description,
    channel,
    channel_config,
    action_id,
    component_id,
    component_type,
    component_display_name,
    component_icon,
    parameter_values,
    source_component_id,
    target_component_id,
    source_field_name,
    target_field_name,
    flow_name,
    flow_description,
    flow_id,
    file_id,
    file_name,
    file_type,
    document_type,
    _private,
    slug,
    integration_url,
    document_id,
    auth_request_id,
    connector_id,
    connector_name,
    provider_label,
    authorization_url,
    expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
