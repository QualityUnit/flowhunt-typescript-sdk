# CompetitorLinkSchema

One backlink of the competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url_from** | **string** |  | [default to undefined]
**domain_from** | **string** |  | [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**url_to** | **string** |  | [default to undefined]
**anchor** | **string** |  | [optional] [default to undefined]
**link_type** | **string** |  | [default to undefined]
**alt** | **string** |  | [optional] [default to undefined]
**placement** | **string** |  | [optional] [default to undefined]
**dofollow** | **boolean** |  | [optional] [default to true]
**first_seen** | **string** |  | [optional] [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**change** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorLinkSchema } from 'flowhunt';

const instance: CompetitorLinkSchema = {
    url_from,
    domain_from,
    title,
    url_to,
    anchor,
    link_type,
    alt,
    placement,
    dofollow,
    first_seen,
    rank,
    change,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
