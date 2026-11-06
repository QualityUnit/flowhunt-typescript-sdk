# LlmsReviewReportResponse

Full stored llms.txt review report for a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**llms_txt_url** | **string** |  | [default to undefined]
**http_status** | **number** |  | [optional] [default to undefined]
**fetch_error** | **string** |  | [optional] [default to undefined]
**raw_content** | **string** |  | [optional] [default to undefined]
**checks** | [**Array&lt;LlmsCheckResultSchema&gt;**](LlmsCheckResultSchema.md) |  | [optional] [default to undefined]
**score** | **number** |  | [default to undefined]
**generated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { LlmsReviewReportResponse } from 'flowhunt';

const instance: LlmsReviewReportResponse = {
    llms_txt_url,
    http_status,
    fetch_error,
    raw_content,
    checks,
    score,
    generated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
