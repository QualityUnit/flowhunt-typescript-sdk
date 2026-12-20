# AnchorSearchMetricPeriod

Search-observation window and optional source dimensions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **string** |  | [default to undefined]
**until** | **string** |  | [default to undefined]
**platform** | **string** |  | [optional] [default to PlatformEnum_Gsc]
**aggregation** | **string** |  | [optional] [default to AggregationEnum_QueryPageObservations]
**countries** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**devices** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchMetricPeriod } from 'flowhunt';

const instance: AnchorSearchMetricPeriod = {
    since,
    until,
    platform,
    aggregation,
    countries,
    devices,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
