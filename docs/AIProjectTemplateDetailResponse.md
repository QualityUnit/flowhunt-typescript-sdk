# AIProjectTemplateDetailResponse

Detail shape — adds required-integration hints. Intentionally omits agents_spec and initial_issues to keep the payload small and avoid leaking the full team graph to clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**version** | **number** |  | [default to undefined]
**role** | **string** |  | [default to undefined]
**team_size_bucket** | **string** |  | [default to undefined]
**integrations_for_card** | **Array&lt;string&gt;** |  | [default to undefined]
**tags** | **Array&lt;string&gt;** |  | [default to undefined]
**aha_pick** | **boolean** |  | [default to undefined]
**popular** | **boolean** |  | [default to undefined]
**setup_time_label** | **string** |  | [default to undefined]
**hire_count** | **number** |  | [default to undefined]
**rating** | **number** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**tagline** | **string** |  | [default to undefined]
**description** | **string** |  | [default to undefined]
**icon_emoji** | **string** |  | [default to undefined]
**icon_color_class** | **string** |  | [default to undefined]
**banner_style** | **string** |  | [default to undefined]
**team_preview** | [**TeamPreview**](TeamPreview.md) |  | [default to undefined]
**required_integrations** | [**Array&lt;RequiredIntegration&gt;**](RequiredIntegration.md) |  | [default to undefined]
**initial_periodic_issue** | [**InitialIssueSeed**](InitialIssueSeed.md) |  | [default to undefined]

## Example

```typescript
import { AIProjectTemplateDetailResponse } from 'flowhunt';

const instance: AIProjectTemplateDetailResponse = {
    id,
    version,
    role,
    team_size_bucket,
    integrations_for_card,
    tags,
    aha_pick,
    popular,
    setup_time_label,
    hire_count,
    rating,
    name,
    tagline,
    description,
    icon_emoji,
    icon_color_class,
    banner_style,
    team_preview,
    required_integrations,
    initial_periodic_issue,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
