# FlowSessionViewResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**session_id** | **string** | Session ID | [default to undefined]
**chatbot_id** | **string** |  | [optional] [default to undefined]
**flow_id** | **string** | Agent ID | [default to undefined]
**workspace_id** | **string** | Workspace ID | [default to undefined]
**created_at** | **string** | Created at | [default to undefined]
**last_msg_at** | **string** |  | [optional] [default to undefined]
**msg_count** | **number** |  | [optional] [default to undefined]
**credits** | **number** |  | [optional] [default to undefined]
**llm_credits** | **number** |  | [optional] [default to undefined]
**chatbot_name** | **string** |  | [optional] [default to undefined]
**flow_name** | **string** |  | [optional] [default to undefined]
**tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**duration** | **number** |  | [optional] [default to undefined]
**ipaddress** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**positive_feedback_count** | **number** |  | [optional] [default to undefined]
**negative_feedback_count** | **number** |  | [optional] [default to undefined]
**error_message_count** | **number** |  | [optional] [default to undefined]
**chat_session_title** | **string** |  | [optional] [default to undefined]
**initial_input_message** | **string** |  | [optional] [default to undefined]
**variables** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**executed_on** | **string** |  | [optional] [default to undefined]
**runner_id** | **string** |  | [optional] [default to undefined]
**runner_name** | **string** |  | [optional] [default to undefined]
**improvement_annotations** | [**Array&lt;SessionImprovementAnnotation&gt;**](SessionImprovementAnnotation.md) |  | [optional] [default to undefined]
**escalated** | **boolean** | Whether the conversation was handed off to a human — true once any human_assist step ran in the session. Sessions that never escalated, including rows persisted before this existed, return false. | [optional] [default to false]

## Example

```typescript
import { FlowSessionViewResponse } from 'flowhunt';

const instance: FlowSessionViewResponse = {
    session_id,
    chatbot_id,
    flow_id,
    workspace_id,
    created_at,
    last_msg_at,
    msg_count,
    credits,
    llm_credits,
    chatbot_name,
    flow_name,
    tags,
    duration,
    ipaddress,
    url,
    positive_feedback_count,
    negative_feedback_count,
    error_message_count,
    chat_session_title,
    initial_input_message,
    variables,
    executed_on,
    runner_id,
    runner_name,
    improvement_annotations,
    escalated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
