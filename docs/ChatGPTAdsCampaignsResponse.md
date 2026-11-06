# ChatGPTAdsCampaignsResponse

One cursor page of campaigns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **Array&lt;{ [key: string]: any; } | null&gt;** | Campaign objects. | [optional] [default to undefined]
**count** | **number** |  | [optional] [default to undefined]
**first_id** | **string** |  | [optional] [default to undefined]
**last_id** | **string** |  | [optional] [default to undefined]
**has_more** | **boolean** | Whether another page is available. | [optional] [default to false]

## Example

```typescript
import { ChatGPTAdsCampaignsResponse } from 'flowhunt';

const instance: ChatGPTAdsCampaignsResponse = {
    data,
    count,
    first_id,
    last_id,
    has_more,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
