# LinkRuleCapacityResponse

A workspace\'s rule count against its plan cap.  ``limit`` and ``remaining`` are omitted (null) for an unlimited plan rather than sent as a negative number, so the import dialog can warn before it submits a batch instead of only after the create call is refused. ``max_keyword_words`` is not workspace-dependent -- it is the same ``MAX_KEYWORD_WORDS`` every rule is validated against -- but this is the endpoint that already answers \"what may this workspace create\", so the import dialog reads the word cap from here rather than a value hard-coded in the browser, where it would drift from the backend\'s own constant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **number** |  | [default to undefined]
**limit** | **number** |  | [optional] [default to undefined]
**remaining** | **number** |  | [optional] [default to undefined]
**max_keyword_words** | **number** |  | [optional] [default to 6]

## Example

```typescript
import { LinkRuleCapacityResponse } from 'flowhunt';

const instance: LinkRuleCapacityResponse = {
    count,
    limit,
    remaining,
    max_keyword_words,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
