# MCPConnectorOAuthAuthorizationUrlResponse

The provider redirect for one live authorization request.  Handed out only to the user the request was minted for: the URL embeds the single-use ``state`` that authenticates the OAuth callback, and the token it earns is bound to that user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**authorization_url** | **string** |  | [default to undefined]

## Example

```typescript
import { MCPConnectorOAuthAuthorizationUrlResponse } from 'flowhunt';

const instance: MCPConnectorOAuthAuthorizationUrlResponse = {
    authorization_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
