# AmICitedMCPToolSummary

One tool the endpoint serves, as the dashboard lists it.  ``description`` is the tool\'s own description — the same text the agent is given, so the page cannot describe a tool differently from how it behaves. ``kind`` is ``read`` / ``write`` / ``destructive`` / ``external``, derived from the annotations the tool declares.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**description** | **string** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedMCPToolSummary } from 'flowhunt';

const instance: AmICitedMCPToolSummary = {
    name,
    description,
    kind,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
