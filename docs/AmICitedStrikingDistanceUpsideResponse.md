# AmICitedStrikingDistanceUpsideResponse

Which click-through curve the modelled upside used, and how far to trust it.  `provisional` is true until the site\'s own curve exists (#7661). Both fields travel with every response because a modelled number is indistinguishable from a measured one once it is on screen.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_position** | **number** |  | [default to undefined]
**target_ctr** | **number** |  | [default to undefined]
**ctr_curve** | **string** |  | [default to undefined]
**provisional** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedStrikingDistanceUpsideResponse } from 'flowhunt';

const instance: AmICitedStrikingDistanceUpsideResponse = {
    target_position,
    target_ctr,
    ctr_curve,
    provisional,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
