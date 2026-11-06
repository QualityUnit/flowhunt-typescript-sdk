# CommerceProtocolSchema

Detected support for one agentic-commerce protocol (ACP / UCP).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**detected** | **boolean** |  | [optional] [default to false]
**signals** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**manifest_url** | **string** |  | [optional] [default to undefined]
**details** | [**Array&lt;CommerceManifestDetailSchema&gt;**](CommerceManifestDetailSchema.md) |  | [optional] [default to undefined]
**capabilities** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CommerceProtocolSchema } from 'flowhunt';

const instance: CommerceProtocolSchema = {
    id,
    name,
    detected,
    signals,
    manifest_url,
    details,
    capabilities,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
