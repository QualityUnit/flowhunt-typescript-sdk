# GapLinkSchema

One link from a gap site\'s page to a competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor** | **string** |  | [default to undefined]
**url_to** | **string** |  | [default to undefined]
**anchor** | **string** |  | [optional] [default to undefined]
**dofollow** | **boolean** |  | [optional] [default to true]
**first_seen** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { GapLinkSchema } from 'flowhunt';

const instance: GapLinkSchema = {
    competitor,
    url_to,
    anchor,
    dofollow,
    first_seen,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
