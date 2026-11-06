# AmICitedGa4MatchRule

One UTM condition a GA4 visit must meet to count for the channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **string** | The GA4 session dimension: utm_source, utm_medium or utm_campaign | [default to undefined]
**operator** | **string** |  | [default to undefined]
**value** | **string** | Compared without case, e.g. heureka | [default to undefined]

## Example

```typescript
import { AmICitedGa4MatchRule } from 'flowhunt';

const instance: AmICitedGa4MatchRule = {
    field,
    operator,
    value,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
