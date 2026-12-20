# AnchorSearchDensityCell

One occupied half-open density cell over the full saved population.  Count axes use ``[0,1)``, ``[1,2)``, powers of two through ``[8192,16384)``, then ``[16384,infinity)``. Average-position bands use ``[1,11)`` through ``[151,infinity)``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**x_bin** | **number** |  | [default to undefined]
**y_bin** | **number** |  | [default to undefined]
**x_lower** | **number** |  | [default to undefined]
**x_upper** | **number** |  | [default to undefined]
**y_lower** | **number** |  | [default to undefined]
**y_upper** | **number** |  | [default to undefined]
**observations** | **number** |  | [default to undefined]
**mean_referring_pages** | **number** |  | [default to undefined]
**mean_value** | **number** |  | [default to undefined]

## Example

```typescript
import { AnchorSearchDensityCell } from 'flowhunt';

const instance: AnchorSearchDensityCell = {
    x_bin,
    y_bin,
    x_lower,
    x_upper,
    y_lower,
    y_upper,
    observations,
    mean_referring_pages,
    mean_value,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
