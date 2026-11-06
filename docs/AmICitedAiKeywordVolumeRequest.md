# AmICitedAiKeywordVolumeRequest

Request body to fetch how often keywords are asked of AI assistants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | **Array&lt;string&gt;** |  | [default to undefined]
**country** | **string** | ISO alpha-2 tracking country | [optional] [default to 'US']
**domain_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAiKeywordVolumeRequest } from 'flowhunt';

const instance: AmICitedAiKeywordVolumeRequest = {
    keywords,
    country,
    domain_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
