# PageFitSchema

Structural diagnostics for the target page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title_h1_alignment** | **number** |  | [optional] [default to undefined]
**section_coherence** | **number** |  | [default to undefined]
**drifty_headers** | [**Array&lt;DriftyHeaderSchema&gt;**](DriftyHeaderSchema.md) |  | [optional] [default to undefined]
**keyword_by_element** | **{ [key: string]: { [key: string]: number; }; }** |  | [optional] [default to undefined]

## Example

```typescript
import { PageFitSchema } from 'flowhunt';

const instance: PageFitSchema = {
    title_h1_alignment,
    section_coherence,
    drifty_headers,
    keyword_by_element,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
