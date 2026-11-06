# ChatGPTAdsEntitiesResponse

One cursor page of ad groups or ads.  Kept loose like the insights rows: the API returns different keys per resource, and the drill-down tables read them by name.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **Array&lt;{ [key: string]: any; } | null&gt;** | Ad group or ad objects. | [optional] [default to undefined]
**count** | **number** |  | [optional] [default to undefined]
**first_id** | **string** |  | [optional] [default to undefined]
**last_id** | **string** |  | [optional] [default to undefined]
**has_more** | **boolean** | Whether another page is available. | [optional] [default to false]

## Example

```typescript
import { ChatGPTAdsEntitiesResponse } from 'flowhunt';

const instance: ChatGPTAdsEntitiesResponse = {
    data,
    count,
    first_id,
    last_id,
    has_more,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
