# AmICitedAdsRadarAd

One of the most shown ads, described by its newest placement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**snippet** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**advertiser** | **string** |  | [default to undefined]
**advertiser_url** | **string** |  | [optional] [default to undefined]
**advertiser_favicon_url** | **string** |  | [optional] [default to undefined]
**appearances** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**providers** | **{ [key: string]: number; }** |  | [default to undefined]
**prompts** | [**Array&lt;AmICitedAdsRadarAdPrompt&gt;**](AmICitedAdsRadarAdPrompt.md) |  | [optional] [default to undefined]
**first_seen** | **string** |  | [optional] [default to undefined]
**last_seen** | **string** |  | [optional] [default to undefined]
**own** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedAdsRadarAd } from 'flowhunt';

const instance: AmICitedAdsRadarAd = {
    title,
    snippet,
    url,
    domain,
    image_url,
    advertiser,
    advertiser_url,
    advertiser_favicon_url,
    appearances,
    avg_position,
    providers,
    prompts,
    first_seen,
    last_seen,
    own,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
