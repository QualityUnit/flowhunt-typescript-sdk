# UiElementAssistantVariable

A flow variable the element may reference, with the shape of its value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Without braces. | [default to undefined]
**description** | **string** |  | [optional] [default to '']
**is_list** | **boolean** | The value is a list of items. | [optional] [default to false]
**fields** | **Array&lt;string&gt;** | Dotted paths inside the value, or inside one item of a list. | [optional] [default to undefined]

## Example

```typescript
import { UiElementAssistantVariable } from 'flowhunt';

const instance: UiElementAssistantVariable = {
    name,
    description,
    is_list,
    fields,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
