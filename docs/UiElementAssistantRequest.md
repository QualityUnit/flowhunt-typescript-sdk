# UiElementAssistantRequest

Start the UI element assistant for one UI Element node of a flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**flow_id** | **string** | The flow whose UI Element is edited. | [default to undefined]
**instruction** | **string** | What the element should show, or what to change in it. | [default to undefined]
**current_element** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**variables** | [**Array&lt;UiElementAssistantVariable&gt;**](UiElementAssistantVariable.md) | Flow variables the element may reference. | [optional] [default to undefined]

## Example

```typescript
import { UiElementAssistantRequest } from 'flowhunt';

const instance: UiElementAssistantRequest = {
    flow_id,
    instruction,
    current_element,
    variables,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
