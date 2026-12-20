# DomainProfileSchema

Link and traffic figures of one domain, read with the network scan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spam_score** | **number** |  | [optional] [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**referring_main_domains** | **number** |  | [optional] [default to undefined]
**referring_subnets** | **number** |  | [optional] [default to undefined]
**organic_etv** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { DomainProfileSchema } from 'flowhunt';

const instance: DomainProfileSchema = {
    spam_score,
    rank,
    referring_main_domains,
    referring_subnets,
    organic_etv,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
