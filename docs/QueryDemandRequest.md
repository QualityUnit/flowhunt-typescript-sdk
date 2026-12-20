# QueryDemandRequest

A bounded set of selected queries to look up demand for.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**country** | **string** | ISO 3166-1 alpha-2 country code. | [default to undefined]
**language** | **string** | ISO 639-1 language code. | [default to undefined]
**network** | [**PlannerNetwork**](PlannerNetwork.md) |  | [optional] [default to undefined]
**refresh** | **boolean** | Bypass the cached answer and ask Google again. | [optional] [default to false]
**queries** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { QueryDemandRequest } from 'flowhunt';

const instance: QueryDemandRequest = {
    workspace_id,
    domain_id,
    country,
    language,
    network,
    refresh,
    queries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
