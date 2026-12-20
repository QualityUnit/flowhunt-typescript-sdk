# LinkRuleUpdateRequest

Payload for changing one rule\'s editable fields.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**priority** | **number** |  | [optional] [default to undefined]
**locale** | **string** |  | [optional] [default to undefined]
**url_pattern** | **string** |  | [optional] [default to undefined]
**case_sensitive** | **boolean** |  | [optional] [default to false]
**tag_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkRuleUpdateRequest } from 'flowhunt';

const instance: LinkRuleUpdateRequest = {
    keyword,
    destination_url,
    priority,
    locale,
    url_pattern,
    case_sensitive,
    tag_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
