# CmsSourceUpdateRequest

Choose the one system that is the domain\'s CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | [**AmICitedCmsSource**](AmICitedCmsSource.md) |  | [optional] [default to undefined]
**mcp_connector_ids** | **Array&lt;string&gt;** | MCP Connector ids of the CMS; required for wix, github, mcp. | [optional] [default to undefined]

## Example

```typescript
import { CmsSourceUpdateRequest } from 'flowhunt';

const instance: CmsSourceUpdateRequest = {
    source,
    mcp_connector_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
