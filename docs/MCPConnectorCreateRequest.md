# MCPConnectorCreateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Slug-shaped label: must be lowercase ascii — letters, digits, and single underscores between words only (e.g. \&#39;betmana_mcp\&#39;, \&#39;my_mcp_server\&#39;) | [default to undefined]
**url** | **string** | MCP server URL | [default to undefined]
**transport** | **string** | Transport: \&#39;streamable_http\&#39; or \&#39;sse\&#39; | [default to undefined]
**auth_type** | **string** | Auth type: \&#39;none\&#39; | \&#39;bearer\&#39; | \&#39;basic\&#39; | \&#39;custom_header\&#39; | \&#39;oauth\&#39; | \&#39;oauth_authorization_code\&#39; | [optional] [default to 'none']
**auth_payload** | [**MCPConnectorAuthPayload**](MCPConnectorAuthPayload.md) |  | [optional] [default to undefined]
**headers** | **{ [key: string]: string; }** |  | [optional] [default to undefined]

## Example

```typescript
import { MCPConnectorCreateRequest } from 'flowhunt';

const instance: MCPConnectorCreateRequest = {
    name,
    url,
    transport,
    auth_type,
    auth_payload,
    headers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
