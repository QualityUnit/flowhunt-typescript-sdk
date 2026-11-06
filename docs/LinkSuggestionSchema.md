# LinkSuggestionSchema

One (page, rule) pair the generate stage found and the apply stage may write.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**rule_id** | **string** |  | [default to undefined]
**rule_keyword** | **string** |  | [optional] [default to undefined]
**destination_url** | **string** |  | [optional] [default to undefined]
**source_url** | **string** |  | [default to undefined]
**resource_type** | **string** |  | [optional] [default to undefined]
**occurrences** | **number** |  | [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**applied_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkSuggestionSchema } from 'flowhunt';

const instance: LinkSuggestionSchema = {
    suggestion_id,
    domain_id,
    rule_id,
    rule_keyword,
    destination_url,
    source_url,
    resource_type,
    occurrences,
    anchor_text,
    enabled,
    applied_at,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
