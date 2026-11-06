# PageFamilyHealthResponse

One page of every hreflang/canonical anomaly, per check, with its own total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**non_reciprocal_alternates** | [**Array&lt;NonReciprocalAlternateSchema&gt;**](NonReciprocalAlternateSchema.md) |  | [default to undefined]
**non_reciprocal_alternates_total** | **number** |  | [default to undefined]
**alternates_to_bad_targets** | [**Array&lt;AlternateToBadTargetSchema&gt;**](AlternateToBadTargetSchema.md) |  | [default to undefined]
**alternates_to_bad_targets_total** | **number** |  | [default to undefined]
**missing_self_references** | [**Array&lt;MissingSelfReferenceSchema&gt;**](MissingSelfReferenceSchema.md) |  | [default to undefined]
**missing_self_references_total** | **number** |  | [default to undefined]
**duplicate_x_default** | [**Array&lt;DuplicateXDefaultSchema&gt;**](DuplicateXDefaultSchema.md) |  | [default to undefined]
**duplicate_x_default_total** | **number** |  | [default to undefined]
**contested_urls** | [**Array&lt;ContestedUrlSchema&gt;**](ContestedUrlSchema.md) |  | [default to undefined]
**contested_urls_total** | **number** |  | [default to undefined]
**canonical_disagrees_with_google** | [**Array&lt;CanonicalDisagreesWithGoogleSchema&gt;**](CanonicalDisagreesWithGoogleSchema.md) |  | [default to undefined]
**canonical_disagrees_with_google_total** | **number** |  | [default to undefined]
**non_canonical_with_impressions** | [**Array&lt;NonCanonicalWithImpressionsSchema&gt;**](NonCanonicalWithImpressionsSchema.md) |  | [default to undefined]
**non_canonical_with_impressions_total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [default to undefined]

## Example

```typescript
import { PageFamilyHealthResponse } from 'flowhunt';

const instance: PageFamilyHealthResponse = {
    non_reciprocal_alternates,
    non_reciprocal_alternates_total,
    alternates_to_bad_targets,
    alternates_to_bad_targets_total,
    missing_self_references,
    missing_self_references_total,
    duplicate_x_default,
    duplicate_x_default_total,
    contested_urls,
    contested_urls_total,
    canonical_disagrees_with_google,
    canonical_disagrees_with_google_total,
    non_canonical_with_impressions,
    non_canonical_with_impressions_total,
    limit,
    offset,
    date_range,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
