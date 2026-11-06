# ContestedUrlSchema

A URL that two different canonical heads both claim as their alternate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**url_key** | **string** |  | [default to undefined]
**claimed_by** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { ContestedUrlSchema } from 'flowhunt';

const instance: ContestedUrlSchema = {
    url,
    url_key,
    claimed_by,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
