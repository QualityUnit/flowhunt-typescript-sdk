# LinkPartnerCreateRequest

A person or company the workspace exchanges links with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**email** | **string** |  | [optional] [default to undefined]
**company** | **string** |  | [optional] [default to undefined]
**website** | **string** |  | [optional] [default to undefined]
**linkedin** | **string** |  | [optional] [default to undefined]
**x** | **string** |  | [optional] [default to undefined]
**phone** | **string** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**offered_domains** | **Array&lt;string&gt;** | Domains this partner can offer, one item per domain | [optional] [default to undefined]
**stage** | [**LinkPartnerStage**](LinkPartnerStage.md) |  | [optional] [default to undefined]
**next_follow_up_on** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPartnerCreateRequest } from 'flowhunt';

const instance: LinkPartnerCreateRequest = {
    name,
    email,
    company,
    website,
    linkedin,
    x,
    phone,
    note,
    offered_domains,
    stage,
    next_follow_up_on,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
