# ContentScoreTargetsSchema

Writing targets for the page\'s type, from the on-page signal study.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page_type** | **string** |  | [optional] [default to undefined]
**results_page_type** | **string** |  | [optional] [default to undefined]
**_do** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**avoid** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { ContentScoreTargetsSchema } from 'flowhunt';

const instance: ContentScoreTargetsSchema = {
    page_type,
    results_page_type,
    _do,
    avoid,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
