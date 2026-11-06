# AIStudioMCPConnectionResponse

Connection details for the always-on AI Studio MCP endpoint.  There is nothing to provision, so this carries no credential: clients obtain one themselves over OAuth.  ``tools`` rides along rather than living on its own endpoint: the page needs it on the same render and it is the same read for every workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mcp_url** | **string** |  | [default to undefined]
**is_plan_eligible** | **boolean** |  | [default to undefined]
**tools** | [**Array&lt;AIStudioMCPToolSummary&gt;**](AIStudioMCPToolSummary.md) |  | [default to undefined]

## Example

```typescript
import { AIStudioMCPConnectionResponse } from 'flowhunt';

const instance: AIStudioMCPConnectionResponse = {
    mcp_url,
    is_plan_eligible,
    tools,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
