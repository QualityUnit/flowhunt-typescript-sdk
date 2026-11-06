# ChatGPTAdsProductFilter

One catalogue condition inside a product set.  Three rules the API documents and this rejects locally instead of spending a request on: the field and operator both come from fixed lists, the ordering operators apply only to the two numeric fields, and comparison values travel as strings even when they are numbers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **string** | Catalogue attribute to match on. | [default to undefined]
**operator** | **string** | in for membership; gt/gte/lt/lte for price and star_rating only. | [default to undefined]
**values** | **Array&lt;string&gt;** | Values to match. Numbers are sent as strings, e.g. [\&quot;4.5\&quot;]. An ordering operator takes exactly one. | [default to undefined]

## Example

```typescript
import { ChatGPTAdsProductFilter } from 'flowhunt';

const instance: ChatGPTAdsProductFilter = {
    field,
    operator,
    values,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
