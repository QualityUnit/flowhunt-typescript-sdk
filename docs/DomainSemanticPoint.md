# DomainSemanticPoint

One plotted point in the domain-wide semantic map payload.  A single flat shape covers all three point types; fields that don\'t apply to a given ``type`` stay ``None`` (``host``/``you`` only appear on ``title`` points, ``rank``/``meta`` only on ``prompt`` points, ``promptId`` on both ``prompt`` and ``query`` points).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**type** | [**DomainSemanticPointType**](DomainSemanticPointType.md) |  | [default to undefined]
**x** | **number** |  | [default to undefined]
**y** | **number** |  | [default to undefined]
**cluster** | **string** |  | [optional] [default to undefined]
**label** | **string** |  | [default to undefined]
**promptId** | **string** |  | [optional] [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**meta** | **string** |  | [optional] [default to undefined]
**host** | **string** |  | [optional] [default to undefined]
**you** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { DomainSemanticPoint } from 'flowhunt';

const instance: DomainSemanticPoint = {
    id,
    type,
    x,
    y,
    cluster,
    label,
    promptId,
    rank,
    meta,
    host,
    you,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
