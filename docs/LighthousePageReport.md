# LighthousePageReport

Normalized PageSpeed result for one sampled URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**directory** | **string** |  | [default to undefined]
**status** | **string** |  | [optional] [default to StatusEnum_Queued]
**error** | **string** |  | [optional] [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**lighthouse_version** | **string** |  | [optional] [default to undefined]
**final_url** | **string** |  | [optional] [default to undefined]
**categories** | [**LighthouseCategoryScores**](LighthouseCategoryScores.md) |  | [optional] [default to undefined]
**metrics** | [**LighthouseMetrics**](LighthouseMetrics.md) |  | [optional] [default to undefined]
**field_data** | [**LighthouseFieldData**](LighthouseFieldData.md) |  | [optional] [default to undefined]
**resources** | [**LighthouseResources**](LighthouseResources.md) |  | [optional] [default to undefined]
**audits** | [**Array&lt;LighthouseAudit&gt;**](LighthouseAudit.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LighthousePageReport } from 'flowhunt';

const instance: LighthousePageReport = {
    url,
    directory,
    status,
    error,
    fetched_at,
    lighthouse_version,
    final_url,
    categories,
    metrics,
    field_data,
    resources,
    audits,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
