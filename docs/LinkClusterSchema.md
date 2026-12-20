# LinkClusterSchema

Domains that mostly link to each other (#11270).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domains** | **Array&lt;string&gt;** |  | [default to undefined]
**density** | **number** | Linked pairs out of every possible pair | [default to undefined]
**linked_pairs** | **number** |  | [default to undefined]
**swaps** | **number** | Pairs that link both ways | [default to undefined]
**loop** | **boolean** | One-way links run in a circle, a link wheel | [default to undefined]
**risk** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkClusterSchema } from 'flowhunt';

const instance: LinkClusterSchema = {
    domains,
    density,
    linked_pairs,
    swaps,
    loop,
    risk,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
