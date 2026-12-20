# IssueScanSpeed

Field data for the origin and lab results for a few pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**crux** | [**IssueScanCrux**](IssueScanCrux.md) |  | [optional] [default to undefined]
**lab** | [**Array&lt;IssueScanLabPage&gt;**](IssueScanLabPage.md) |  | [optional] [default to undefined]
**lighthouse_report_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { IssueScanSpeed } from 'flowhunt';

const instance: IssueScanSpeed = {
    crux,
    lab,
    lighthouse_report_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
