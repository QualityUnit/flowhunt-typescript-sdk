# RankingsReportResponse

One report for one split and period, exactly as the page shows it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week** | [**RankingsWeekResponse**](RankingsWeekResponse.md) |  | [default to undefined]
**report** | **string** |  | [default to undefined]
**tier** | **string** |  | [default to undefined]
**measures** | **string** |  | [default to undefined]
**engine** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**intent** | **string** |  | [default to undefined]
**period** | **string** |  | [default to undefined]
**data_from** | **string** |  | [optional] [default to undefined]
**data_to** | **string** |  | [optional] [default to undefined]
**available_weeks** | **number** |  | [optional] [default to 0]
**data** | **{ [key: string]: any; }** | The report\&#39;s payload: &#x60;status&#x60; (ok, not_enough_data or collecting_data), its totals and its ranked &#x60;rows&#x60;. | [default to undefined]
**license** | [**RankingsLicenseResponse**](RankingsLicenseResponse.md) |  | [default to undefined]

## Example

```typescript
import { RankingsReportResponse } from 'flowhunt';

const instance: RankingsReportResponse = {
    week,
    report,
    tier,
    measures,
    engine,
    category,
    intent,
    period,
    data_from,
    data_to,
    available_weeks,
    data,
    license,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
