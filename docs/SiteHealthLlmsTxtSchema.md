# SiteHealthLlmsTxtSchema

What /llms.txt said, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**present** | **boolean** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**validator_score** | **number** |  | [optional] [default to undefined]
**failed_check_ids** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { SiteHealthLlmsTxtSchema } from 'flowhunt';

const instance: SiteHealthLlmsTxtSchema = {
    present,
    status_code,
    validator_score,
    failed_check_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
