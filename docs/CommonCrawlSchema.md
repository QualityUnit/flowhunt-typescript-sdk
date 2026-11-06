# CommonCrawlSchema

Common Crawl crawlability + index presence for the domain origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reachability** | [**CommonCrawlReachabilitySchema**](CommonCrawlReachabilitySchema.md) |  | [optional] [default to undefined]
**index** | [**CommonCrawlIndexSchema**](CommonCrawlIndexSchema.md) |  | [optional] [default to undefined]
**history** | [**Array&lt;CommonCrawlHistoryEntrySchema&gt;**](CommonCrawlHistoryEntrySchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CommonCrawlSchema } from 'flowhunt';

const instance: CommonCrawlSchema = {
    reachability,
    index,
    history,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
