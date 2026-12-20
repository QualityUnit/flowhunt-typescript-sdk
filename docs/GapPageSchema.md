# GapPageSchema

A page of a gap site with its links to the competitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**links** | [**Array&lt;GapLinkSchema&gt;**](GapLinkSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { GapPageSchema } from 'flowhunt';

const instance: GapPageSchema = {
    url,
    title,
    rank,
    links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
