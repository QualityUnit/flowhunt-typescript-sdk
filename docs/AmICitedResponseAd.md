# AmICitedResponseAd

A sponsored placement an engine returned alongside its answer.  Mirrors DataForSEO\'s ``chat_gpt_ad`` element (issue #7202). Kept apart from the cited sources: a paid placement is not a citation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**snippet** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**advertiser_name** | **string** |  | [optional] [default to undefined]
**advertiser_url** | **string** |  | [optional] [default to undefined]
**advertiser_favicon_url** | **string** |  | [optional] [default to undefined]
**rank_group** | **number** |  | [optional] [default to undefined]
**rank_absolute** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedResponseAd } from 'flowhunt';

const instance: AmICitedResponseAd = {
    title,
    snippet,
    url,
    domain,
    image_url,
    advertiser_name,
    advertiser_url,
    advertiser_favicon_url,
    rank_group,
    rank_absolute,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
