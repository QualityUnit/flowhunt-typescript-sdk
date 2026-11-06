# AmICitedCitationsTimeseriesRow

One bucket on the timeseries chart.  ``citations[label] = count`` for every series rendered on that day. Days with zero for a tracked series still get an entry with ``0`` so the chart draws flat segments cleanly.  ``total`` is that day\'s count across *every* brand/host, not just the rendered series — the denominator a share must be taken over. Summing the visible series instead makes the top-N cut inflate every share.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **string** |  | [default to undefined]
**citations** | **{ [key: string]: number; }** |  | [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**positions** | [**{ [key: string]: AvgPositionsValue; }**](AvgPositionsValue.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCitationsTimeseriesRow } from 'flowhunt';

const instance: AmICitedCitationsTimeseriesRow = {
    day,
    citations,
    total,
    positions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
