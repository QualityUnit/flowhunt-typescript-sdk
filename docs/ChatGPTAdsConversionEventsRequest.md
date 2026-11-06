# ChatGPTAdsConversionEventsRequest

A bounded batch sent with the caller\'s Conversions API secret.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**conversions_api_key** | **string** |  | [default to undefined]
**pixel_id** | **string** |  | [default to undefined]
**events** | **Array&lt;{ [key: string]: any; } | null&gt;** |  | [default to undefined]
**validate_only** | **boolean** |  | [optional] [default to undefined]
**integration_source** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsConversionEventsRequest } from 'flowhunt';

const instance: ChatGPTAdsConversionEventsRequest = {
    conversions_api_key,
    pixel_id,
    events,
    validate_only,
    integration_source,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
