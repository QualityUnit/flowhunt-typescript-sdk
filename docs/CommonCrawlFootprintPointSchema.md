# CommonCrawlFootprintPointSchema

One host\'s captured-URL count in one published Common Crawl index.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index_id** | **string** |  | [optional] [default to '']
**index_name** | **string** |  | [optional] [default to '']
**index_from** | **string** |  | [optional] [default to undefined]
**index_status** | **string** |  | [optional] [default to 'not_checked']
**capture_count** | **number** |  | [optional] [default to 0]
**capture_count_capped** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { CommonCrawlFootprintPointSchema } from 'flowhunt';

const instance: CommonCrawlFootprintPointSchema = {
    index_id,
    index_name,
    index_from,
    index_status,
    capture_count,
    capture_count_capped,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
