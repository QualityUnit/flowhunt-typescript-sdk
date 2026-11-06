# AmICitedCitationsTimeseriesResponse

Response payload for the AmICited share-over-time charts.  Carries the two distinct metrics side by side, because they answer different questions and are computed over different entities:  * **share of voice** (``series`` / ``rows``) — how often each *brand* is   named in AI answers, from the LLM-extracted brand mentions; * **share of citation** (``citation_series`` / ``citation_rows``) — how   often each *host* is cited as a source, from the cited URLs.  A brand can dominate the prose while its site is barely linked, so the two must never be collapsed into one number.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**series** | **Array&lt;string&gt;** |  | [default to undefined]
**rows** | [**Array&lt;AmICitedCitationsTimeseriesRow&gt;**](AmICitedCitationsTimeseriesRow.md) |  | [default to undefined]
**citation_series** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**citation_rows** | [**Array&lt;AmICitedCitationsTimeseriesRow&gt;**](AmICitedCitationsTimeseriesRow.md) |  | [optional] [default to undefined]
**avg_positions** | [**{ [key: string]: AvgPositionsValue; }**](AvgPositionsValue.md) |  | [optional] [default to undefined]
**citation_share_prev** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCitationsTimeseriesResponse } from 'flowhunt';

const instance: AmICitedCitationsTimeseriesResponse = {
    workspace_id,
    domain_id,
    domain_name,
    start_date,
    end_date,
    series,
    rows,
    citation_series,
    citation_rows,
    avg_positions,
    citation_share_prev,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
