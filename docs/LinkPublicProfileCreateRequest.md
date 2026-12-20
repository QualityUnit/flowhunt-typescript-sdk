# LinkPublicProfileCreateRequest

The caller\'s public link exchange profile (#11378).  Every AmICited user sees a published profile beside their own partners and contacts its owner through these details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**email** | **string** |  | [optional] [default to undefined]
**company** | **string** |  | [optional] [default to undefined]
**website** | **string** |  | [optional] [default to undefined]
**linkedin** | **string** |  | [optional] [default to undefined]
**x** | **string** |  | [optional] [default to undefined]
**phone** | **string** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**offered_domains** | **Array&lt;string&gt;** | Domains you offer links on, one item per domain | [optional] [default to undefined]
**published** | **boolean** | False keeps the profile hidden from others | [optional] [default to true]

## Example

```typescript
import { LinkPublicProfileCreateRequest } from 'flowhunt';

const instance: LinkPublicProfileCreateRequest = {
    name,
    email,
    company,
    website,
    linkedin,
    x,
    phone,
    note,
    offered_domains,
    published,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
