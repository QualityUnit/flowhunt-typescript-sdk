# LinkRunSchema

One apply or removal pass over a domain\'s shop, with its tallies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**scanned** | **number** |  | [default to undefined]
**changed** | **number** |  | [default to undefined]
**links_added** | **number** |  | [default to undefined]
**links_removed** | **number** |  | [default to undefined]
**failed** | **number** |  | [default to undefined]
**snapshot_id** | **string** |  | [optional] [default to undefined]
**processed** | **number** |  | [optional] [default to 0]
**skipped** | **number** |  | [optional] [default to 0]
**zero_matches** | **number** |  | [optional] [default to 0]
**truncated** | **number** |  | [optional] [default to 0]
**error** | **string** |  | [optional] [default to undefined]
**page_source** | **string** |  | [optional] [default to undefined]
**started_at** | **string** |  | [default to undefined]
**finished_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkRunSchema } from 'flowhunt';

const instance: LinkRunSchema = {
    run_id,
    domain_id,
    kind,
    status,
    scanned,
    changed,
    links_added,
    links_removed,
    failed,
    snapshot_id,
    processed,
    skipped,
    zero_matches,
    truncated,
    error,
    page_source,
    started_at,
    finished_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
