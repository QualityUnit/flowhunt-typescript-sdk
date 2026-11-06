# AlternateToBadTargetSchema

An alternate edge whose target redirects, 404s, or is not canonical.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**source_url_key** | **string** |  | [default to undefined]
**target_url** | **string** |  | [default to undefined]
**target_url_key** | **string** |  | [default to undefined]
**hreflang** | **string** |  | [default to undefined]
**reason** | **string** |  | [default to undefined]

## Example

```typescript
import { AlternateToBadTargetSchema } from 'flowhunt';

const instance: AlternateToBadTargetSchema = {
    source_url,
    source_url_key,
    target_url,
    target_url_key,
    hreflang,
    reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
