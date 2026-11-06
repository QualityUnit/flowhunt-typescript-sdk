# FreshnessUrlEventSchema

One URL a host added to or removed from its sitemaps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**day** | **string** |  | [default to undefined]
**event** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**normalized_url** | **string** |  | [default to undefined]
**path** | **string** |  | [default to undefined]
**directory** | **string** |  | [default to undefined]
**lastmod** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { FreshnessUrlEventSchema } from 'flowhunt';

const instance: FreshnessUrlEventSchema = {
    host,
    day,
    event,
    url,
    normalized_url,
    path,
    directory,
    lastmod,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
