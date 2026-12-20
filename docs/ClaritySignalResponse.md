# ClaritySignalResponse

One frustration or error signal across the site.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signal** | **string** | rage_clicks, dead_clicks, quickbacks, error_clicks, excessive_scrolls or script_errors | [default to undefined]
**sessions** | **number** |  | [default to undefined]
**count** | **number** |  | [default to undefined]
**rate** | **number** |  | [default to undefined]
**previous_rate** | **number** |  | [default to undefined]

## Example

```typescript
import { ClaritySignalResponse } from 'flowhunt';

const instance: ClaritySignalResponse = {
    signal,
    sessions,
    count,
    rate,
    previous_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
