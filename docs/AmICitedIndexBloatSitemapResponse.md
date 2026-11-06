# AmICitedIndexBloatSitemapResponse

What the sitemap observation ledger says about one URL.  Absent on a row means the ledger has nothing for that URL. On a host we have only crawled since March that says nothing about February, which is what `sitemap_observed_since` on the report exists to bound.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**in_sitemap** | **boolean** |  | [default to undefined]
**first_seen** | **string** |  | [optional] [default to undefined]
**last_seen** | **string** |  | [optional] [default to undefined]
**lastmod** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedIndexBloatSitemapResponse } from 'flowhunt';

const instance: AmICitedIndexBloatSitemapResponse = {
    in_sitemap,
    first_seen,
    last_seen,
    lastmod,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
