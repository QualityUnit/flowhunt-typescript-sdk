# CommonCrawlReachabilitySchema

CCBot\'s live homepage fetch, classified against the baseline UA.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [optional] [default to 'site_error']
**robots_allowed** | **boolean** |  | [optional] [default to true]
**http_status** | **number** |  | [optional] [default to undefined]
**final_url** | **string** |  | [optional] [default to undefined]
**is_challenge** | **boolean** |  | [optional] [default to false]
**elapsed_ms** | **number** |  | [optional] [default to undefined]
**baseline_status** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CommonCrawlReachabilitySchema } from 'flowhunt';

const instance: CommonCrawlReachabilitySchema = {
    status,
    robots_allowed,
    http_status,
    final_url,
    is_challenge,
    elapsed_ms,
    baseline_status,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
