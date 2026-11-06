# AmICitedUnifiedKeywordIntentBucket

One search intent\'s share of the filtered keyword set.  `intent` is one of the closed set or `unlabelled`, which is a real bucket rather than a dropped row: those keywords are part of the domain\'s demand and a split that omitted them would not add up to the table\'s own total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**intent** | **string** |  | [default to undefined]
**keywords** | **number** |  | [optional] [default to 0]
**clicks** | **number** |  | [optional] [default to 0]
**impressions** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AmICitedUnifiedKeywordIntentBucket } from 'flowhunt';

const instance: AmICitedUnifiedKeywordIntentBucket = {
    intent,
    keywords,
    clicks,
    impressions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
