# AmICitedEshopSegmentCustomersResponse

One page of customers, and how many the filter matched.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | [**Array&lt;AmICitedEshopSegmentCustomer&gt;**](AmICitedEshopSegmentCustomer.md) |  | [default to undefined]
**total** | **number** | Customers matching the filter, not the page — so the table can say how far through the segment the reader is. | [default to undefined]
**offset** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**max_page_size** | **number** |  | [default to undefined]
**recency** | [**Array&lt;AmICitedEshopSegmentRecencyBand&gt;**](AmICitedEshopSegmentRecencyBand.md) | How the whole filter is distributed by days since the last order — the segment\&#39;s shape, not the page\&#39;s. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**stores_customer_identity** | **boolean** | False when this shop imports its customers anonymised, in which case every identity field carries the mask and the export is off. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentCustomersResponse } from 'flowhunt';

const instance: AmICitedEshopSegmentCustomersResponse = {
    customers,
    total,
    offset,
    limit,
    max_page_size,
    recency,
    currency_code,
    stores_customer_identity,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
