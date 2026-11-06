# AmICitedSourceFreshness

How recently a cited page says it was last modified (#7206).  ``signal`` records *which* claim this came from — ``json_ld``, ``meta``, ``time_element``, ``microdata``, ``sitemap``, ``published`` or ``http_header``, in that order of trustworthiness — because they are not equally reliable and the UI badges the weak ones.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**modified_at** | **string** |  | [optional] [default to undefined]
**signal** | **string** |  | [optional] [default to undefined]
**age_days** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSourceFreshness } from 'flowhunt';

const instance: AmICitedSourceFreshness = {
    modified_at,
    signal,
    age_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
