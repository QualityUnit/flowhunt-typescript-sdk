# ChatGPTAdsEventSettingCreateRequest

A conversion event definition, which conversion bidding requires.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**event_type** | **string** | One of the documented standard events, or &#x60;custom&#x60;. | [default to undefined]
**source_ids** | **Array&lt;string&gt;** | Exactly one conversion source id, as the API requires. | [default to undefined]
**attribution_window_days** | **number** |  | [optional] [default to undefined]
**custom_event_name** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsEventSettingCreateRequest } from 'flowhunt';

const instance: ChatGPTAdsEventSettingCreateRequest = {
    name,
    event_type,
    source_ids,
    attribution_window_days,
    custom_event_name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
