# CommonCrawlLatestSchema

Everything Common Crawl tells us about a host, from its newest capture.  Taken from the most recent index the host was actually *in*, so the numbers describe a real footprint rather than the zeros of an index it was absent from. ``indexed`` on the row says whether it is still in the latest index.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index_id** | **string** |  | [optional] [default to '']
**index_name** | **string** |  | [optional] [default to '']
**index_from** | **string** |  | [optional] [default to undefined]
**capture_count** | **number** |  | [optional] [default to 0]
**capture_count_capped** | **boolean** |  | [optional] [default to false]
**last_capture_at** | **string** |  | [optional] [default to undefined]
**unique_url_count** | **number** |  | [optional] [default to 0]
**unique_digest_count** | **number** |  | [optional] [default to 0]
**html_count** | **number** |  | [optional] [default to 0]
**total_bytes** | **number** |  | [optional] [default to 0]
**median_bytes** | **number** |  | [optional] [default to 0]
**status_distribution** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**mime_distribution** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**language_distribution** | **{ [key: string]: number; }** |  | [optional] [default to undefined]

## Example

```typescript
import { CommonCrawlLatestSchema } from 'flowhunt';

const instance: CommonCrawlLatestSchema = {
    index_id,
    index_name,
    index_from,
    capture_count,
    capture_count_capped,
    last_capture_at,
    unique_url_count,
    unique_digest_count,
    html_count,
    total_bytes,
    median_bytes,
    status_distribution,
    mime_distribution,
    language_distribution,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
