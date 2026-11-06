# CitationAnalysisResponse

Per-prompt coverage-and-gaps payload (Deliverable A).  ``sources`` is the positional list the per-source columns of each coverage row\'s ``per_source_similarity`` align to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt** | [**PromptRefSchema**](PromptRefSchema.md) |  | [default to undefined]
**n_sources** | **number** |  | [default to undefined]
**n_skipped** | **number** |  | [default to undefined]
**sources** | [**Array&lt;SourceRefSchema&gt;**](SourceRefSchema.md) |  | [optional] [default to undefined]
**domain_citations** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**domain_avg_position** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**domain_web_vitals** | [**{ [key: string]: AmICitedSourceWebVitals; }**](AmICitedSourceWebVitals.md) |  | [optional] [default to undefined]
**prompt_coverage** | [**CoverageRowSchema**](CoverageRowSchema.md) |  | [optional] [default to undefined]
**coverage** | [**Array&lt;CoverageRowSchema&gt;**](CoverageRowSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CitationAnalysisResponse } from 'flowhunt';

const instance: CitationAnalysisResponse = {
    prompt,
    n_sources,
    n_skipped,
    sources,
    domain_citations,
    domain_avg_position,
    domain_web_vitals,
    prompt_coverage,
    coverage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
