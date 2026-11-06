# ChatGPTAdsAdUpdateRequest

Fields of an existing ad that the API lets you change.  The creative is all-or-nothing and must carry its `type` and a `file_id`: sending `creative.title` alone is rejected with \"Missing required parameter: \'creative.type\'\", and a complete creative without a file is rejected with \"creative.file_id is required unless the campaign is product_feed or creative.type is product_ad_template\". Both verified live.  So a creative edit reuses the ad\'s current `file_id` — the single-ad read returns it — unless `image_url` is given, in which case the new image is uploaded first. Editing a creative sends the ad back to review (`review_status` returns to `in_review`), which the caller is told about rather than left to discover.  An ad cannot be moved between ad groups (`ad_group_id` is rejected).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**creative_type** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**body** | **string** |  | [optional] [default to undefined]
**target_url** | **string** |  | [optional] [default to undefined]
**price** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**file_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsAdUpdateRequest } from 'flowhunt';

const instance: ChatGPTAdsAdUpdateRequest = {
    name,
    creative_type,
    title,
    body,
    target_url,
    price,
    image_url,
    file_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
