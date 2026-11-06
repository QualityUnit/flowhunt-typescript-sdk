# LinkPreviewResponse

What the rules would write on one page, computed on demand and not stored.  `matches` is empty for several different reasons, which the other fields tell apart: the fetch failed (`error`), the response was not a 200 (`status_code`), the URL is a PDF or an image rather than a page and so has no words to match (`is_html`, `content_type`), it falls outside the domain\'s scope patterns (`in_scope`), or no rule matched its words. `can_apply` is false when the domain has no connected shop, in which case these matches are advice a person places by hand and no apply run will write them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**final_url** | **string** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**content_type** | **string** |  | [optional] [default to undefined]
**is_html** | **boolean** |  | [optional] [default to false]
**language** | **string** |  | [optional] [default to undefined]
**in_scope** | **boolean** |  | [optional] [default to true]
**can_apply** | **boolean** |  | [optional] [default to false]
**matches** | [**Array&lt;LinkPreviewMatchSchema&gt;**](LinkPreviewMatchSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPreviewResponse } from 'flowhunt';

const instance: LinkPreviewResponse = {
    url,
    final_url,
    status_code,
    error,
    content_type,
    is_html,
    language,
    in_scope,
    can_apply,
    matches,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
