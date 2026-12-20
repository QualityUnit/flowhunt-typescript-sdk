# LinkAiCitationsSchema

How often AI answers to this domain\'s prompts cited the page and its site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **number** |  | [default to undefined]
**page** | **number** | Citations of the offered page | [default to undefined]
**site** | **number** | Citations of any page on the offering site | [default to undefined]
**prompts** | **number** | Prompts whose answers cited the site | [default to undefined]
**engines** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkAiCitationsSchema } from 'flowhunt';

const instance: LinkAiCitationsSchema = {
    window_days,
    page,
    site,
    prompts,
    engines,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
