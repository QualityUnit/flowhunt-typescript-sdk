# BacklinkStatisticsResponse

How many backlinks were added, by whom, and how links changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**previous_start_date** | **string** |  | [default to undefined]
**previous_end_date** | **string** |  | [default to undefined]
**days** | [**Array&lt;BacklinkStatisticsDaySchema&gt;**](BacklinkStatisticsDaySchema.md) |  | [default to undefined]
**current** | [**BacklinkStatisticsTotalsSchema**](BacklinkStatisticsTotalsSchema.md) |  | [default to undefined]
**previous** | [**BacklinkStatisticsTotalsSchema**](BacklinkStatisticsTotalsSchema.md) |  | [default to undefined]
**people** | [**Array&lt;BacklinkStatisticsSegmentSchema&gt;**](BacklinkStatisticsSegmentSchema.md) |  | [default to undefined]
**source_domains** | [**Array&lt;BacklinkStatisticsSegmentSchema&gt;**](BacklinkStatisticsSegmentSchema.md) |  | [default to undefined]
**destinations** | [**Array&lt;BacklinkStatisticsSegmentSchema&gt;**](BacklinkStatisticsSegmentSchema.md) |  | [default to undefined]
**link_types** | [**Array&lt;BacklinkStatisticsSegmentSchema&gt;**](BacklinkStatisticsSegmentSchema.md) |  | [default to undefined]
**statuses** | [**Array&lt;BacklinkStatisticsSegmentSchema&gt;**](BacklinkStatisticsSegmentSchema.md) |  | [default to undefined]
**domain_rank_bands** | [**Array&lt;BacklinkStatisticsSegmentSchema&gt;**](BacklinkStatisticsSegmentSchema.md) |  | [default to undefined]

## Example

```typescript
import { BacklinkStatisticsResponse } from 'flowhunt';

const instance: BacklinkStatisticsResponse = {
    start_date,
    end_date,
    previous_start_date,
    previous_end_date,
    days,
    current,
    previous,
    people,
    source_domains,
    destinations,
    link_types,
    statuses,
    domain_rank_bands,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
