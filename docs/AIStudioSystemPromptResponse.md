# AIStudioSystemPromptResponse

A chatbot persona written from the AI Studio wizard\'s answers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**system_prompt** | **string** | System message for the generated flow\&#39;s AI Agent node. | [default to undefined]
**agent_name** | **string** | Short display name for the chatbot. | [default to undefined]
**greeting** | **string** | The chatbot\&#39;s opening message to a visitor. | [default to undefined]
**starter_questions** | **Array&lt;string&gt;** | Questions a visitor would plausibly open the chat with. | [optional] [default to undefined]

## Example

```typescript
import { AIStudioSystemPromptResponse } from 'flowhunt';

const instance: AIStudioSystemPromptResponse = {
    system_prompt,
    agent_name,
    greeting,
    starter_questions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
