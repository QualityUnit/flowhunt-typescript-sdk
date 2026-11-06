# AmICitedDataChatRequest

One question about this workspace\'s reports.  The workspace is not a field: it arrives as the authenticated query parameter every AmICited route already carries. A model-supplied workspace is what ``presentation/mcp/amicited/tools/_base.scoped`` exists to prevent, and the rule holds one layer up too.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** | The question to answer from this workspace\&#39;s reports | [default to undefined]
**session_id** | **string** |  | [optional] [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**start_date** | **string** |  | [optional] [default to undefined]
**end_date** | **string** |  | [optional] [default to undefined]
**comparison_start_date** | **string** |  | [optional] [default to undefined]
**comparison_end_date** | **string** |  | [optional] [default to undefined]
**model** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedDataChatRequest } from 'flowhunt';

const instance: AmICitedDataChatRequest = {
    message,
    session_id,
    domain_id,
    start_date,
    end_date,
    comparison_start_date,
    comparison_end_date,
    model,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
