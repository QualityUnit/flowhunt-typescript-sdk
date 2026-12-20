# BrokenPageSchema

A page of the domain that other sites link to and that errors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [default to undefined]
**backlinks** | **number** |  | [default to undefined]
**location** | **string** |  | [optional] [default to undefined]
**suggested_redirect** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { BrokenPageSchema } from 'flowhunt';

const instance: BrokenPageSchema = {
    url,
    status_code,
    referring_domains,
    backlinks,
    location,
    suggested_redirect,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
