# LinkPreviewMatchSchema

One rule that would link the previewed page, and what it would write.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_id** | **string** |  | [default to undefined]
**rule_keyword** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**occurrences** | **number** |  | [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPreviewMatchSchema } from 'flowhunt';

const instance: LinkPreviewMatchSchema = {
    rule_id,
    rule_keyword,
    destination_url,
    occurrences,
    anchor_text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
