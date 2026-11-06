# ChatGPTAdsAdCreateRequest

A new chat-card ad. Enters review and serves only once approved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_group_id** | **string** |  | [default to undefined]
**name** | **string** | Internal name; never shown to users. | [default to undefined]
**status** | **string** | Required by the API; paused unless asked for. | [optional] [default to StatusEnum_Paused]
**title** | **string** | Headline, 3-50 characters. | [default to undefined]
**body** | **string** | Body, max 100. | [default to undefined]
**creative_type** | **string** |  | [optional] [default to CreativeTypeEnum_ChatCard]
**target_url** | **string** |  | [optional] [default to undefined]
**price** | **string** |  | [optional] [default to undefined]
**idempotency_key** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**file_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsAdCreateRequest } from 'flowhunt';

const instance: ChatGPTAdsAdCreateRequest = {
    ad_group_id,
    name,
    status,
    title,
    body,
    creative_type,
    target_url,
    price,
    idempotency_key,
    image_url,
    file_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
