# RankingsMetaResponse

Everything a page needs before it asks for a report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week** | [**RankingsWeekResponse**](RankingsWeekResponse.md) |  | [default to undefined]
**weeks** | **Array&lt;string&gt;** | Published weeks, newest first. | [default to undefined]
**engines** | [**Array&lt;RankingsEngineResponse&gt;**](RankingsEngineResponse.md) |  | [default to undefined]
**periods** | **Array&lt;string&gt;** |  | [default to undefined]
**default_period** | **string** |  | [default to undefined]
**reports** | [**Array&lt;RankingsReportInfoResponse&gt;**](RankingsReportInfoResponse.md) |  | [default to undefined]
**thresholds** | **{ [key: string]: number; }** |  | [default to undefined]
**license** | [**RankingsLicenseResponse**](RankingsLicenseResponse.md) |  | [default to undefined]

## Example

```typescript
import { RankingsMetaResponse } from 'flowhunt';

const instance: RankingsMetaResponse = {
    week,
    weeks,
    engines,
    periods,
    default_period,
    reports,
    thresholds,
    license,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
