# AmICitedTopDomainsResponse

Response payload for the AmICited top-cited-domains view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**entries** | [**Array&lt;AmICitedTopDomainEntry&gt;**](AmICitedTopDomainEntry.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedTopDomainsResponse } from 'flowhunt';

const instance: AmICitedTopDomainsResponse = {
    workspace_id,
    domain_id,
    entries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
