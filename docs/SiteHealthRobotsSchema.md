# SiteHealthRobotsSchema

What robots.txt said, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched** | **boolean** |  | [default to undefined]
**http_status** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**bots** | [**Array&lt;SiteHealthBotAccessSchema&gt;**](SiteHealthBotAccessSchema.md) |  | [default to undefined]
**declared_sitemaps** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { SiteHealthRobotsSchema } from 'flowhunt';

const instance: SiteHealthRobotsSchema = {
    fetched,
    http_status,
    error,
    bots,
    declared_sitemaps,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
