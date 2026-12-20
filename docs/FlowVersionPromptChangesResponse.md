# FlowVersionPromptChangesResponse

Agents whose system prompt changed in a flow version.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version_nr** | **number** | Version number | [default to undefined]
**previous_version_nr** | **number** |  | [optional] [default to undefined]
**changes** | [**Array&lt;FlowPromptChange&gt;**](FlowPromptChange.md) | Agents whose system prompt differs from the previous version | [default to undefined]

## Example

```typescript
import { FlowVersionPromptChangesResponse } from 'flowhunt';

const instance: FlowVersionPromptChangesResponse = {
    version_nr,
    previous_version_nr,
    changes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
