# MCPConnectorTestResponse

Result of a live test-connection against the connector\'s MCP server. ``success`` is True when the handshake succeeded and tools were enumerated (the list may still be empty if the server exposes none); otherwise ``error`` carries a human-readable reason.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **boolean** |  | [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**tools** | [**Array&lt;MCPConnectorTestTool&gt;**](MCPConnectorTestTool.md) |  | [optional] [default to undefined]
**oauth_ready** | **boolean** | True when a per-user OAuth connector is configured and ready for user authorization. | [optional] [default to false]

## Example

```typescript
import { MCPConnectorTestResponse } from 'flowhunt';

const instance: MCPConnectorTestResponse = {
    success,
    error,
    tools,
    oauth_ready,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
