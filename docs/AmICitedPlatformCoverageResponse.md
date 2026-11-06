# AmICitedPlatformCoverageResponse

One engine\'s coverage over the window, and the counts behind it.  Never blended with another engine\'s: Google and Bing anonymise differently, and one percentage across both would describe neither.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**site_clicks** | **number** |  | [optional] [default to undefined]
**site_impressions** | **number** |  | [optional] [default to undefined]
**named_clicks** | **number** |  | [optional] [default to 0]
**named_impressions** | **number** |  | [optional] [default to 0]
**page_clicks** | **number** |  | [optional] [default to 0]
**page_impressions** | **number** |  | [optional] [default to 0]
**query_coverage** | **number** |  | [optional] [default to undefined]
**page_coverage** | **number** |  | [optional] [default to undefined]
**imported_from** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPlatformCoverageResponse } from 'flowhunt';

const instance: AmICitedPlatformCoverageResponse = {
    platform,
    site_clicks,
    site_impressions,
    named_clicks,
    named_impressions,
    page_clicks,
    page_impressions,
    query_coverage,
    page_coverage,
    imported_from,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
