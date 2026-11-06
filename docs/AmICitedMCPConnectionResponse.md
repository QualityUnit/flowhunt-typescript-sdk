# AmICitedMCPConnectionResponse

Connection details for the always-on AmICited MCP endpoint.  There is nothing to provision, so this carries no credential: clients obtain one themselves over OAuth, or send an existing workspace API key.  ``tools`` rides along rather than living on its own endpoint: the page needs it on the same render, it is the same read for every workspace, and a second request would only add a second way for the two to disagree. ``request_fee_credits`` rides along for the same reason: the page shows the per-request fee before anyone connects, read from the rate that bills it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mcp_url** | **string** |  | [default to undefined]
**is_plan_eligible** | **boolean** |  | [default to undefined]
**tools** | [**Array&lt;AmICitedMCPToolSummary&gt;**](AmICitedMCPToolSummary.md) |  | [default to undefined]
**request_fee_credits** | **number** | Credits each billable MCP request costs: tools/call, tools/list, resources/read | [default to undefined]

## Example

```typescript
import { AmICitedMCPConnectionResponse } from 'flowhunt';

const instance: AmICitedMCPConnectionResponse = {
    mcp_url,
    is_plan_eligible,
    tools,
    request_fee_credits,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
