# MarketingAudienceRequest

Which audience a composed message is aimed at.  Exactly one target: a workspace (fans out to its configured recipients on the workspace\'s own cadence) or a person (their personal 24h digest).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_workspace_id** | **string** |  | [optional] [default to undefined]
**target_user_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MarketingAudienceRequest } from 'flowhunt';

const instance: MarketingAudienceRequest = {
    target_workspace_id,
    target_user_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
