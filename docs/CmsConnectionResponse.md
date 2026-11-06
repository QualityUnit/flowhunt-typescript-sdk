# CmsConnectionResponse

Which CMS a domain uses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** |  | [default to undefined]
**source** | **string** |  | [optional] [default to undefined]
**platform** | **string** |  | [optional] [default to undefined]
**site** | **string** |  | [optional] [default to undefined]
**content_types** | [**Array&lt;LinkResourceType&gt;**](LinkResourceType.md) |  | [optional] [default to undefined]
**mcp_connector_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CmsConnectionResponse } from 'flowhunt';

const instance: CmsConnectionResponse = {
    connected,
    source,
    platform,
    site,
    content_types,
    mcp_connector_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
