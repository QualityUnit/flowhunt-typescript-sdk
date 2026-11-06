# CampaignBlock

One content block. Fields are per-type and all optional but `type`.  Deliberately loose rather than a discriminated union: the renderer already ignores what a block type does not use, and a strict union would reject a campaign the moment the block catalogue grew.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [default to undefined]
**text** | **string** |  | [optional] [default to undefined]
**heading** | **string** |  | [optional] [default to undefined]
**background** | **string** |  | [optional] [default to undefined]
**button_color** | **string** |  | [optional] [default to undefined]
**button_text** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**src** | **string** |  | [optional] [default to undefined]
**alt** | **string** |  | [optional] [default to undefined]
**href** | **string** |  | [optional] [default to undefined]
**html** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CampaignBlock } from 'flowhunt';

const instance: CampaignBlock = {
    type,
    text,
    heading,
    background,
    button_color,
    button_text,
    url,
    src,
    alt,
    href,
    html,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
