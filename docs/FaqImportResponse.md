# FaqImportResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**successful** | [**Array&lt;FaqResponse&gt;**](FaqResponse.md) | List of successfully imported FAQs | [default to undefined]
**failed** | [**Array&lt;FailedFaqItem&gt;**](FailedFaqItem.md) | List of FAQs that failed to import | [default to undefined]
**sanitized** | [**Array&lt;SanitizedFaqItem&gt;**](SanitizedFaqItem.md) | FAQs that imported successfully but had HTML/links stripped | [optional] [default to undefined]
**total_attempted** | **number** | Total number of FAQs attempted | [default to undefined]
**total_successful** | **number** | Number of successfully imported FAQs | [default to undefined]
**total_failed** | **number** | Number of failed FAQs | [default to undefined]
**total_sanitized** | **number** | Number of imported FAQs that had HTML/links stripped | [optional] [default to 0]
**created_categories** | [**Array&lt;ImportedCategoryItem&gt;**](ImportedCategoryItem.md) | Categories the import created from the CSV\&#39;s category column | [optional] [default to undefined]

## Example

```typescript
import { FaqImportResponse } from 'flowhunt';

const instance: FaqImportResponse = {
    successful,
    failed,
    sanitized,
    total_attempted,
    total_successful,
    total_failed,
    total_sanitized,
    created_categories,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
