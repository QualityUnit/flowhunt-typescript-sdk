# ChatGPTAdsConnectionResponse

Whether the workspace is connected, plus the ad account when it is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** | Whether a ChatGPT Ads integration exists for the workspace. | [default to undefined]
**ad_account_id** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**timezone** | **string** |  | [optional] [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**review_status** | **string** |  | [optional] [default to undefined]
**preview_url** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsConnectionResponse } from 'flowhunt';

const instance: ChatGPTAdsConnectionResponse = {
    connected,
    ad_account_id,
    name,
    url,
    status,
    timezone,
    currency_code,
    review_status,
    preview_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
