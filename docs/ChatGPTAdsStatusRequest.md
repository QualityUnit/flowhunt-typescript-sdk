# ChatGPTAdsStatusRequest

A state transition for one campaign, ad group or ad.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** | Target state. &#x60;active&#x60; starts spending, &#x60;paused&#x60; stops it, &#x60;archived&#x60; retires the entity. | [default to undefined]

## Example

```typescript
import { ChatGPTAdsStatusRequest } from 'flowhunt';

const instance: ChatGPTAdsStatusRequest = {
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
