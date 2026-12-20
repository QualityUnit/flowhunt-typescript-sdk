# LinkRuleSchema

One keyword-to-URL rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**keyword** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**priority** | **number** |  | [default to undefined]
**locale** | **string** |  | [optional] [default to undefined]
**url_pattern** | **string** |  | [optional] [default to undefined]
**case_sensitive** | **boolean** |  | [optional] [default to false]
**source** | **string** |  | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkRuleSchema } from 'flowhunt';

const instance: LinkRuleSchema = {
    rule_id,
    domain_id,
    keyword,
    destination_url,
    status,
    priority,
    locale,
    url_pattern,
    case_sensitive,
    source,
    tag_id,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
