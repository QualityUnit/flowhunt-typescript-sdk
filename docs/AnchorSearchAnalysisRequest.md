# AnchorSearchAnalysisRequest

Validated filters for explicitly starting an anchor analysis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**since** | **string** |  | [default to undefined]
**until** | **string** |  | [default to undefined]
**link_scope** | [**AnchorSearchLinkScope**](AnchorSearchLinkScope.md) |  | [optional] [default to undefined]
**include_approximate** | **boolean** |  | [optional] [default to false]
**countries** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**devices** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchAnalysisRequest } from 'flowhunt';

const instance: AnchorSearchAnalysisRequest = {
    workspace_id,
    since,
    until,
    link_scope,
    include_approximate,
    countries,
    devices,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
