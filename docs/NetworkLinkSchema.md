# NetworkLinkSchema

Links one domain of the network gives another.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **string** |  | [default to undefined]
**target** | **string** |  | [default to undefined]
**backlinks** | **number** |  | [default to undefined]
**nofollow** | **number** |  | [optional] [default to 0]
**first_seen** | **string** |  | [optional] [default to undefined]
**reciprocal** | **boolean** | The target links back to the source | [default to undefined]

## Example

```typescript
import { NetworkLinkSchema } from 'flowhunt';

const instance: NetworkLinkSchema = {
    source,
    target,
    backlinks,
    nofollow,
    first_seen,
    reciprocal,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
