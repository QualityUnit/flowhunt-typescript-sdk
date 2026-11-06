# SiteAuditCorrelationSchema

One correlation between a graph measure and what a page earns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**measure** | **string** |  | [default to undefined]
**against** | **string** |  | [default to undefined]
**coefficient** | **number** |  | [optional] [default to undefined]
**rank_coefficient** | **number** |  | [optional] [default to undefined]
**pages** | **number** |  | [default to undefined]

## Example

```typescript
import { SiteAuditCorrelationSchema } from 'flowhunt';

const instance: SiteAuditCorrelationSchema = {
    measure,
    against,
    coefficient,
    rank_coefficient,
    pages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
