# FreshnessCoverageReasonsSchema

Why cited pages carry no date.  ``no_date + fetch_failed + not_checked`` is exactly ``total_urls - analyzed_urls``: ``not_checked`` has no observation yet, ``fetch_failed`` errored or answered something other than 200, ``no_date`` was read and stated no date.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**no_date** | **number** |  | [optional] [default to 0]
**fetch_failed** | **number** |  | [optional] [default to 0]
**not_checked** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { FreshnessCoverageReasonsSchema } from 'flowhunt';

const instance: FreshnessCoverageReasonsSchema = {
    no_date,
    fetch_failed,
    not_checked,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
