# IssueScanPages

The site audit run the scan started, mirrored from its run row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**audit_run_id** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**urls_planned** | **number** |  | [optional] [default to undefined]
**urls_fetched** | **number** |  | [optional] [default to undefined]
**urls_failed** | **number** |  | [optional] [default to undefined]
**recent** | [**Array&lt;IssueScanPage&gt;**](IssueScanPage.md) |  | [optional] [default to undefined]

## Example

```typescript
import { IssueScanPages } from 'flowhunt';

const instance: IssueScanPages = {
    audit_run_id,
    status,
    urls_planned,
    urls_fetched,
    urls_failed,
    recent,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
