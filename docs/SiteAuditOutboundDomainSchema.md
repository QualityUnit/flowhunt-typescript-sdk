# SiteAuditOutboundDomainSchema

One foreign host the domain links out to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**source_pages** | **number** |  | [default to undefined]
**nofollow_links** | **number** |  | [default to undefined]
**sample_target_url** | **string** |  | [default to undefined]
**first_seen** | **string** |  | [default to undefined]
**last_seen** | **string** |  | [default to undefined]

## Example

```typescript
import { SiteAuditOutboundDomainSchema } from 'flowhunt';

const instance: SiteAuditOutboundDomainSchema = {
    host,
    links,
    source_pages,
    nofollow_links,
    sample_target_url,
    first_seen,
    last_seen,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
