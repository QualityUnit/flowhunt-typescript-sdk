# CommonCrawlIndexSchema

Whether the host is in the latest Common Crawl index.  ``status`` is indexed / not_indexed / not_checked / error. The default says the pair has never been asked — never that the host is absent from the crawl.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [optional] [default to 'not_checked']
**index_id** | **string** |  | [optional] [default to undefined]
**index_name** | **string** |  | [optional] [default to undefined]
**capture_count** | **number** |  | [optional] [default to 0]
**capture_count_capped** | **boolean** |  | [optional] [default to false]
**last_capture_at** | **string** |  | [optional] [default to undefined]
**status_distribution** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CommonCrawlIndexSchema } from 'flowhunt';

const instance: CommonCrawlIndexSchema = {
    status,
    index_id,
    index_name,
    capture_count,
    capture_count_capped,
    last_capture_at,
    status_distribution,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
