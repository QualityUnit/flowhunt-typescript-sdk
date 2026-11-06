# AmICitedSourceDetailResponse

Response payload for the Sources drill-down drawer (one host).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**host** | **string** |  | [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**urls** | **number** |  | [default to undefined]
**pages** | [**Array&lt;AmICitedSourceDetailPage&gt;**](AmICitedSourceDetailPage.md) |  | [default to undefined]
**responses** | [**Array&lt;AmICitedSourceDetailResponseRow&gt;**](AmICitedSourceDetailResponseRow.md) |  | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSourceDetailResponse } from 'flowhunt';

const instance: AmICitedSourceDetailResponse = {
    workspace_id,
    domain_id,
    domain_name,
    host,
    is_you,
    citations,
    urls,
    pages,
    responses,
    prompt_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
