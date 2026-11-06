# PageFamilyTrafficSchema

One family: its head, its members, and the summed traffic of both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**family_id** | **string** |  | [default to undefined]
**head_url** | **string** |  | [default to undefined]
**head_traffic** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [default to undefined]
**member_count** | **number** |  | [default to undefined]
**covered_members** | **number** |  | [default to undefined]
**covered_share** | **number** |  | [optional] [default to undefined]
**organic_clicks** | **number** |  | [default to undefined]
**organic_impressions** | **number** |  | [default to undefined]
**paid_clicks** | **number** |  | [default to undefined]
**visits** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**by_language** | [**Array&lt;PageFamilyLanguageTotalSchema&gt;**](PageFamilyLanguageTotalSchema.md) |  | [default to undefined]
**members** | [**Array&lt;PageFamilyTrafficMemberSchema&gt;**](PageFamilyTrafficMemberSchema.md) |  | [default to undefined]

## Example

```typescript
import { PageFamilyTrafficSchema } from 'flowhunt';

const instance: PageFamilyTrafficSchema = {
    family_id,
    head_url,
    head_traffic,
    member_count,
    covered_members,
    covered_share,
    organic_clicks,
    organic_impressions,
    paid_clicks,
    visits,
    conversions,
    by_language,
    members,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
