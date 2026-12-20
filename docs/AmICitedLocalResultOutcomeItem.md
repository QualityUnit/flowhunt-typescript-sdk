# AmICitedLocalResultOutcomeItem

What happened to one submitted result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **number** | Position of the result in the request. | [default to undefined]
**outcome** | **string** | &#x60;created&#x60; stored a new answer, &#x60;updated&#x60; replaced that day\&#39;s answer, &#x60;unchanged&#x60; matched what is already stored, &#x60;rejected&#x60; was not stored (see &#x60;error_code&#x60;). | [default to undefined]
**prompt_id** | **string** |  | [optional] [default to undefined]
**prompt_created** | **boolean** | The prompt did not exist and was created for this result. | [optional] [default to false]
**response_id** | **string** |  | [optional] [default to undefined]
**error_code** | **string** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedLocalResultOutcomeItem } from 'flowhunt';

const instance: AmICitedLocalResultOutcomeItem = {
    index,
    outcome,
    prompt_id,
    prompt_created,
    response_id,
    error_code,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
