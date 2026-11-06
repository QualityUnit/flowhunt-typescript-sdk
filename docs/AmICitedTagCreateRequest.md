# AmICitedTagCreateRequest

Schema for creating an AmICited tag.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_hash** | **string** | Hash of the AmICitedDomain this tag belongs to. | [default to undefined]
**name** | **string** |  | [default to undefined]
**color** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedTagCreateRequest } from 'flowhunt';

const instance: AmICitedTagCreateRequest = {
    domain_hash,
    name,
    color,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
