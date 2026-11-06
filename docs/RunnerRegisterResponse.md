# RunnerRegisterResponse

`POST /v2/runners/register` payload — combines the new runner row with a fresh runner-scoped OAuth2 token pair. The daemon persists the token pair to `~/.flowhunt/config.json` and uses it from then on; the bootstrap token used to make this call is revoked server-side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**runner** | [**RunnerResponse**](RunnerResponse.md) |  | [default to undefined]
**access_token** | **string** |  | [default to undefined]
**refresh_token** | **string** |  | [optional] [default to undefined]
**token_type** | **string** |  | [optional] [default to 'bearer']
**expires_in** | **number** |  | [default to undefined]
**mcp_url** | **string** |  | [default to undefined]

## Example

```typescript
import { RunnerRegisterResponse } from 'flowhunt';

const instance: RunnerRegisterResponse = {
    runner,
    access_token,
    refresh_token,
    token_type,
    expires_in,
    mcp_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
