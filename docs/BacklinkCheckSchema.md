# BacklinkCheckSchema

One recorded backlink check.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked_at** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**fetch_method** | **string** |  | [optional] [default to undefined]
**transition** | **string** |  | [optional] [default to undefined]
**link_found** | **boolean** |  | [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]
**rel** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**issues** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**source_status_code** | **number** |  | [optional] [default to undefined]
**destination_status_code** | **number** |  | [optional] [default to undefined]
**destination_final_url** | **string** |  | [optional] [default to undefined]
**relevancy_score** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkCheckSchema } from 'flowhunt';

const instance: BacklinkCheckSchema = {
    checked_at,
    status,
    fetch_method,
    transition,
    link_found,
    anchor_text,
    rel,
    issues,
    source_status_code,
    destination_status_code,
    destination_final_url,
    relevancy_score,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
