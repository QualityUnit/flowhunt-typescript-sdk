# AmICitedSerpFeature

One element of the results page beside the organic listings.  ``type`` is DataForSEO\'s item type (``featured_snippet``, ``people_also_ask``, ``local_pack``, ``video``, ``ai_overview``, ...). For an AI Overview ``entries`` are the pages it cites.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [optional] [default to undefined]
**rank_group** | **number** |  | [optional] [default to undefined]
**rank_absolute** | **number** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**text** | **string** |  | [optional] [default to undefined]
**entries** | [**Array&lt;AmICitedSerpFeatureEntry&gt;**](AmICitedSerpFeatureEntry.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSerpFeature } from 'flowhunt';

const instance: AmICitedSerpFeature = {
    type,
    rank_group,
    rank_absolute,
    title,
    url,
    domain,
    text,
    entries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
