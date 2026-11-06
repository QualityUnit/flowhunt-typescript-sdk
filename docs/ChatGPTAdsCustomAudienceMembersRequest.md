# ChatGPTAdsCustomAudienceMembersRequest

Add or remove file-backed or inline audience members.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **string** |  | [default to undefined]
**file_id** | **string** |  | [optional] [default to undefined]
**identifiers** | **Array&lt;{ [key: string]: string; }&gt;** |  | [optional] [default to undefined]
**expected_revision** | **number** |  | [optional] [default to undefined]
**idempotency_key** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsCustomAudienceMembersRequest } from 'flowhunt';

const instance: ChatGPTAdsCustomAudienceMembersRequest = {
    action,
    file_id,
    identifiers,
    expected_revision,
    idempotency_key,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
