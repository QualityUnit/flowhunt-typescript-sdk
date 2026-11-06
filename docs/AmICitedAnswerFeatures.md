# AmICitedAnswerFeatures

Answer widgets captured for one run.  Missing from ``serp_features`` means the run predates capture or used an unsupported provider. The capture status distinguishes a completed empty result from incomplete coverage with no detected elements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **number** |  | [optional] [default to SchemaVersionEnum_NUMBER_1]
**capture_status** | **string** |  | [default to undefined]
**html_status** | **string** |  | [default to undefined]
**html_archive_id** | **string** |  | [optional] [default to undefined]
**elements** | [**Array&lt;AmICitedAnswerFeatureElement&gt;**](AmICitedAnswerFeatureElement.md) |  | [optional] [default to undefined]
**counts** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**truncated** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedAnswerFeatures } from 'flowhunt';

const instance: AmICitedAnswerFeatures = {
    schema_version,
    capture_status,
    html_status,
    html_archive_id,
    elements,
    counts,
    truncated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
