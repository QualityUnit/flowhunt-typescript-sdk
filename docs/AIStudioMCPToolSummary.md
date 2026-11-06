# AIStudioMCPToolSummary

One tool the endpoint serves, as the dashboard lists it.  ``description`` is the tool\'s own description — the same text the agent is given, so the page cannot describe a tool differently from how it behaves. ``kind`` is ``read`` / ``write`` / ``destructive`` / ``external``, derived from the annotations the tool declares. ``toolset`` is the one area the tool is filed under (``flows``, ``runs``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**description** | **string** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]
**toolset** | **string** |  | [default to undefined]

## Example

```typescript
import { AIStudioMCPToolSummary } from 'flowhunt';

const instance: AIStudioMCPToolSummary = {
    name,
    description,
    kind,
    toolset,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
