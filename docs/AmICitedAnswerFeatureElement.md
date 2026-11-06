# AmICitedAnswerFeatureElement

One bounded, non-executable preview of an answer widget.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** |  | [default to undefined]
**vendor_type** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**path** | **string** |  | [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**text** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**product_id** | **string** |  | [optional] [default to undefined]
**offer_id** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**table** | [**AmICitedAnswerFeatureTable**](AmICitedAnswerFeatureTable.md) |  | [optional] [default to undefined]
**visibility** | **string** |  | [optional] [default to VisibilityEnum_Unknown]
**metadata** | **{ [key: string]: any; }** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAnswerFeatureElement } from 'flowhunt';

const instance: AmICitedAnswerFeatureElement = {
    kind,
    vendor_type,
    source,
    path,
    title,
    text,
    url,
    product_id,
    offer_id,
    image_url,
    table,
    visibility,
    metadata,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
